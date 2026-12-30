# System Architecture (Mermaid)

A single diagram of the job-dispatch pipeline: a scheduler instantiates a
`Job`, which composes the `sql` and `email` layers at runtime. Queries
self-route to one of two databases via a file-header tag, and jobs with no
rows exit without sending.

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

## Reading the diagram

- **Triggers** — `cron` runs jobs unattended; the Typer CLI can also invoke a
  job manually (`--dry-run` previews results without sending).
- **The empty-result gate** — every job funnels through `results.empty?`. Empty
  means log-and-exit; only non-empty results proceed to formatting and send.
- **Header-based routing** — `Query` reads the first line of each `.sql` file
  and matches it against two keyword sets to pick an engine *before* any network
  call. An unrecognized header raises immediately.
- **Runtime composition** — `Job` pulls results from `sql`, hands them to
  `formatting`, and delivers through `email`; the three layers stay independent.
- **Recorded delivery** — each send is logged as delivered or failed, and a
  failed send marks the run as failed.
- **Unattended credentials** — they resolve from env/keyring at startup, so
  scheduled runs need no interactive input.
- **Monitoring** (not shown) — each run is recorded and compared with the crontab,
  so Zabbix can alert on a job that failed or never started. See
  [the README](README.md#monitoring-noticing-the-job-that-didnt-run).
