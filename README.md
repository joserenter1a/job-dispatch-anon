# Automated Job Dispatch System

A scheduled, unattended reporting pipeline that queries internal databases,
builds formatted spreadsheet attachments, and emails them to the right people —
all triggered by instantiating a single `Job` object.

> This is a public, anonymized write-up of a system originally built for an
> enterprise back-office environment. Hostnames, credentials, schema, business
> logic, and organization-specific details have been removed or genericized.
> No source code, SQL, or proprietary data is included here.

---

## What it does

Every morning (and on other schedules), a set of reports needs to leave a
database and land in someone's inbox as a clean Excel file: sales trends,
pricing checks, customer summaries, low-activity alerts, and so on.

Historically this was manual — someone ran a query, exported to Excel, and
forwarded it. This system replaces that entirely. A report is now **declared,
not performed**:

```python
Job(
    subject="Sales Metrics Summary",
    results=query("weekly_sales_metrics"),
    target="recipient@example.com",
)
```

Instantiating that object runs the whole pipeline: execute the query, format
the result, build the attachment, send the email, and log the outcome. If the
query returns no rows, the job exits silently and nothing is sent. This makes
jobs safe to run unattended on a schedule — they only speak up when they have
something to say.

---

## Architecture

```mermaid
flowchart TD
    subgraph trigger["Triggers"]
        cron["cron / scheduler"]
        cli["dispatch CLI (Typer)<br/>status · logs · jobs run · db ping"]
    end

    cron --> job
    cli -.->|"jobs run --dry-run"| job

    subgraph jobs["jobs/"]
        job["Job(subject, results, target)"]
        batch["BatchJob<br/>recipient → attachment map"]
        gate{"results.empty?"}
        job --> gate
        batch --> gate
    end

    gate -->|"yes"| skip["log + exit<br/>(send nothing)"]
    gate -->|"no"| fmt

    subgraph sql["sql/"]
        query["Query(query_name, **bind_params)"]
        header{"read 1st-line<br/>header tag"}
        pg_engine["PostgreSQL engine<br/>(psycopg)"]
        ms_engine["MS SQL engine<br/>(pyodbc)"]
        query --> header
        header -->|"-- postgres / pg / custom"| pg_engine
        header -->|"-- sbi / mssql / ms"| ms_engine
        header -->|"no match"| raise["raise: unknown engine"]
    end

    job -->|"query('name')"| query
    pg_engine --> pg[("PostgreSQL<br/>analytics store")]
    ms_engine --> ms[("MS SQL<br/>legacy ERP")]
    pg --> df["pandas DataFrame"]
    ms --> df
    df --> job

    subgraph format["jobs/formatting"]
        fmt["build_excel_attachment(df)"]
        excel["ExcelAttachment<br/>.xlsx path + HTML table"]
        fmt --> excel
    end

    subgraph email["email/"]
        send["send_email(...)"]
        mime["MIME multipart<br/>(body + attachment)"]
        smtp["SMTP relay"]
        send --> mime --> smtp
    end

    excel --> send
    smtp --> inbox["Recipient inbox"]

    subgraph secrets["sql/security"]
        cred["credentials<br/>env vars → keyring fallback"]
    end
    cred -.->|"at startup"| pg_engine
    cred -.->|"at startup"| ms_engine

    classDef default fill:#ffffff,stroke:#8899aa,color:#111827;
    classDef store fill:#e8f0fe,stroke:#4285f4,color:#0b2a5b;
    classDef decision fill:#fef7e0,stroke:#f9ab00,color:#5c3d00;
    classDef exit fill:#fce8e6,stroke:#ea4335,color:#611a15;
    class pg,ms store;
    class gate,header decision;
    class skip,raise exit;

    style trigger fill:#f3f4f6,stroke:#9ca3af,color:#111827;
    style jobs fill:#f3f4f6,stroke:#9ca3af,color:#111827;
    style sql fill:#f3f4f6,stroke:#9ca3af,color:#111827;
    style format fill:#f3f4f6,stroke:#9ca3af,color:#111827;
    style email fill:#f3f4f6,stroke:#9ca3af,color:#111827;
    style secrets fill:#f3f4f6,stroke:#9ca3af,color:#111827;
```

### Package responsibilities

| Package    | Responsibility                                                                                                          |
| ---------- | ----------------------------------------------------------------------------------------------------------------------- |
| `sql/`   | Engine initialization, credential resolution, SQL file loading, and**engine routing driven by a file-header tag** |
| `jobs/`  | Orchestrates the full pipeline — receives results, builds the attachment, triggers the send, gates on empty results    |
| `email/` | SMTP construction and delivery; Pydantic data models for attachments and recipients                                     |

The three packages are separated by concern and are independent of each other.
`jobs` composes `sql` and `email` at runtime. All are installed as an editable
local package, so cross-package imports resolve without path manipulation.

---

## Design decisions

### 1. The query file *is* the routing config

The system talks to two very different databases: a modern PostgreSQL analytics
store and a legacy MS SQL ERP. Rather than track "which query goes to which
database" in a config file or a decorator, **each `.sql` file declares its own
engine on the first line**:

```sql
-- postgres
SELECT order_id, customer, total FROM orders WHERE status = 'open';
```

```sql
-- mssql
EXEC schema.salesMetricsSummary '';
```

At runtime the `Query` object reads that first line, tokenizes, and
matches it against two keyword sets to pick the right engine — before any network
call is made. If the header is missing or unrecognized, it raises immediately.

The payoff: a **single `Query` instance runs files against both databases
interchangeably**. Adding a query that hits a different database requires no
code change — just the right header tag. Routing lives next to the thing it
routes.

### 2. Empty results are a first-class signal

`Job` treats an empty result set as "nothing to report" and exits without
sending. Filtering can happen either server-side (SQL) or client-side (on the
`DataFrame`) — the DataFrame's `empty` property is the single gate for whether
an email goes out. Scheduled jobs therefore stay quiet by default and only
email when the data warrants it.

### 3. One object, whole pipeline

Adding a new report is two steps: write a `.sql` file, and instantiate a `Job`.
The class encapsulates query execution → Excel writing → HTML table rendering →
MIME assembly → SMTP delivery → structured logging. The public surface is a
keyword-only constructor; everything else is private. A `BatchJob` variant maps
many recipients to many attachments for personalized, per-recipient sends.

### 4. Attachments modeled with types

A small Pydantic hierarchy (`Attachment` → `ExcelAttachment` / `PDFAttachment`)
carries both the file path and the presentation data (an inline HTML table for
Excel, a display alias for PDF). The email layer switches on the attachment
type to decide how to build the message body — so the "what" of an attachment
is decoupled from the "how" of sending it.

### 5. Every delivery leaves a record

Each send is logged as delivered or failed. A failed send doesn't stop the
reports after it, but it does mark the run as failed, so
[monitoring](#monitoring-noticing-the-job-that-didnt-run) raises an alert.

### 6. No secrets in source

Credentials are resolved at startup from environment variables first, then a
system keyring fallback — no interactive input during scheduled runs.

---

## Monitoring: noticing the job that didn't run

Jobs stay quiet when they have nothing to report, so a missing email is
ambiguous: there was nothing to send, or the job broke. Monitoring settles which.

```mermaid
flowchart LR
    cron["cron"] --> run["job run"]
    run -->|"start, finish,<br/>first error"| records[("run records")]
    crontab["crontab<br/>(what should have run)"] --> status
    records -->|"what did run"| status["GET /jobs/status"]
    sources[("databases and<br/>legacy files")] --> ready["GET /ready"]
    status --> zabbix["Zabbix"]
    ready --> zabbix
    zabbix --> alert["one alert per job,<br/>with the reason"]
```

**Scheduled jobs.** The shared logging setup records when each run started, when
it finished and the first error it logged. The API compares those records with
the crontab and reports each job as `ok` or what went wrong:

```json
{"jobs": [
  {"name": "daily_sales", "status": "ok"},
  {"name": "weekly_summary", "status": "did not start when due at 2026-01-05 06:00"},
  {"name": "price_check", "status": "price_check crashed: KeyError: 'unit_price'"}
]}
```

**Data sources.** A readiness endpoint reads from every source in parallel, under
one time limit, and returns 503 with the reason if any of them fails. It is
separate from the liveness check: a process can be up and still unable to do its
job.

Choices behind it:

- **Compare against the schedule.** A job that never starts can't report its own
  failure, so the crontab is the list of what to expect. New jobs are covered
  without registering them anywhere.
- **Count logged errors, not just exit codes.** A refused email is logged and the
  job carries on, so the exit code alone would call that run a success.
- **One alert per job.** Zabbix discovers the jobs from the endpoint. With a
  single shared alert, a second failure would be hidden behind the first.
- **Keep the last result while a job is running.** A job that fails every time
  stays one open problem instead of clearing and re-alerting on each run.
- **Alert on silence too.** If the API is down, there is no status to read, so
  missing data raises its own alert.
- **Never let monitoring break a report.** If a run can't be recorded, the job
  logs a warning and carries on.

---

## Operational CLI

A companion developer CLI makes the system observable without touching the
codebase:

| Command                | Purpose                                                                          |
| ---------------------- | -------------------------------------------------------------------------------- |
| `status`             | DB connections, last run times, and recent errors at a glance                    |
| `logs`               | View/filter the dispatch log (`--tail`, `--level`, `--grep`, `--follow`) |
| `jobs list / show`   | Inspect registered jobs — SQL, filters, recipients, schedule                    |
| `jobs run --dry-run` | Preview a job's results without sending                                          |
| `jobs validate`      | Static-check every query/filter/reference across all job files                   |
| `db ping / query`    | Test connectivity and run a named query as a table                               |

---

## Tech stack

- **Python 3.13**, managed with [uv](https://docs.astral.sh/uv/)
- **SQLAlchemy** engines over PostgreSQL (`psycopg`) and MS SQL (`pyodbc`)
- **pandas** for result handling and Excel/HTML rendering (`openpyxl`)
- **Pydantic** for credential and attachment/email models
- **Typer** for building an interactive CLI
- **smtplib** + `email.mime` for delivery over an internal SMTP relay
- **cron** for unattended scheduling
- **FastAPI** for the status and readiness endpoints, polled by **Zabbix** for alerting
- **keyring** / environment variables for secret resolution
