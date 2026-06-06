# Data Engineering Zoomcamp — A Phone-Friendly, End-to-End Story

> A simplified, step-by-step walkthrough of this entire repository, written for someone
> building a career as an **Analytics Engineer**. Every tool and step is explained in
> ~2 lines, plus where it's used in a real job.

---

## The Big Picture First

Think of this whole repo as **one factory** that takes raw NYC taxi-trip files off the
internet, cleans them, stores them, transforms them into business-ready tables, and serves
them for analysis. Each module is one station of that factory, all using the **same dataset**
(NYC yellow & green taxi rides), so you see one problem solved 7 different ways with
industry-standard tools.

```
Raw data on internet (taxi CSV/Parquet files)
        |
 (1) Docker + Terraform   -> set up the environment & cloud infra
        |
 (2) Kestra               -> orchestrate/schedule the data pipeline
        |
 Workshop: dlt            -> smartly ingest data from APIs
        |
 (3) BigQuery             -> store huge data in a cloud warehouse
        |
 (4) dbt                  -> transform raw -> clean -> business tables (THE analytics engineer job)
        |
 (5) Bruin                -> an all-in-one alternative to do all of the above
        |
 (6) Spark                -> process data too big for one machine (batch)
        |
 (7) Kafka/Flink          -> process data live as it arrives (streaming)
```

As an **analytics engineer**, your home base is **Module 4 (dbt)** and **Module 3
(warehouse/SQL)**. The other modules are the context around your job that you must
understand to work with data engineers.

---

## Module 1 — Docker & Terraform (Set up the kitchen)

**Goal:** Get a database running on your laptop and create cloud infrastructure, in a
repeatable way.

### Tools
- **Docker** — Packages an app + everything it needs into a "container" so it runs
  identically anywhere. Solves "but it works on my computer."
- **Docker Compose** — Runs several containers together with one command (e.g. database +
  admin UI), defined in a `docker-compose.yaml`.
- **PostgreSQL** — A classic SQL database where we first store the taxi data.
- **pgAdmin** — A web UI to click around and query the Postgres database.
- **Terraform** — "Infrastructure as Code": you declare the cloud resources you want in a
  file, and it creates/destroys them reproducibly.

### Steps (story)
1. **Write a Python ingestion script** (`ingest_data.py`): downloads a taxi CSV, reads it in
   **chunks** (100k rows so memory doesn't explode) with `pandas`, loads into Postgres via
   `SQLAlchemy`; `tqdm` shows progress.
2. **Containerize it** with a `Dockerfile`: installs Python + deps (via the fast `uv` tool),
   copies the script in, runs it automatically.
3. **`docker-compose.yaml`** spins up two containers: `pgdatabase` (Postgres, port 5432) and
   `pgadmin` (web UI, port 8085). Run with `docker compose up`.
4. **Query the data** in pgAdmin to confirm it loaded.
5. **Terraform** creates Google Cloud resources: `terraform init` (set up) -> `terraform plan`
   (preview) -> `terraform apply` (build) -> `terraform destroy` (tear down to stop paying).

### Real-world use
Every data team runs services in **Docker**. **Terraform** is how companies manage cloud
infra (the GitOps way) — BigQuery datasets, buckets, permissions. Knowing it makes you stand
out as an AE.

---

## Module 2 — Workflow Orchestration with Kestra (The conductor)

**Goal:** Don't run scripts by hand. Schedule them, chain them, retry on failure, monitor them.

### Tools
- **Workflow orchestrator** — Runs pipeline steps in the right order, on a schedule, and alerts
  you when something breaks. (Airflow is the famous one; this course uses Kestra for simplicity.)
- **Kestra** — Define pipelines ("flows") in **YAML** with `inputs`, `variables`, and `tasks`.
- **Data Lake** — Cheap cloud storage (e.g. Google Cloud Storage) where raw files are dumped
  before processing.

### Steps (story) — `04_postgres_taxi.yaml`
1. **Inputs**: pick taxi color, year, month — the flow is parameterized and reusable.
2. **Extract**: downloads the taxi `.csv.gz` and unzips it.
3. **Create tables**: makes the final table and a temporary **staging table**.
4. **Load**: `CopyIn` bulk-loads the CSV into staging (fast).
5. **Unique ID**: computes an `md5` hash of key columns -> each row gets a fingerprint to
   prevent duplicates.
6. **MERGE**: inserts only rows not already present (`WHEN NOT MATCHED`) — **idempotent**, so
   re-running never duplicates data.
7. **Scheduled & GCP versions** run this automatically every month, loading to the cloud.

### Real-world use
Orchestration is the **backbone of every data platform**. In a job you maintain Airflow/
Dagster/Prefect/Kestra pipelines that run nightly. The **staging -> merge -> idempotent** pattern
is exactly what production looks like.

---

## Workshop — dlt (Smart ingestion)

**Goal:** Pull data from APIs/sources without writing fragile custom code.

- **dlt (data load tool)** — A Python library that reads from an API, auto-detects the schema,
  flattens nested JSON, and loads **incrementally** (only new data).

**Steps:** point dlt at an API -> it paginates automatically -> normalizes nested JSON into flat
tables -> remembers what it loaded and fetches only new records next time.

**Real-world use:** Ingestion (the "EL" of ELT) is half of data engineering. dlt/Fivetran/
Airbyte replace hand-written extractors. Knowing dlt shows modern ingestion fluency.

---

## Module 3 — Data Warehouse with BigQuery (The big storage)

**Goal:** Store and query *huge* datasets fast and cheaply in the cloud.

### Tools
- **Data Warehouse** — A cloud database built for analytics (reading billions of rows), not app
  transactions. Separates storage from compute.
- **BigQuery** — Google's serverless warehouse; you just run SQL and are billed mostly by **how
  much data each query scans**.
- **External table** — Points at files in cloud storage without copying them in.
- **Partitioning** — Physically splits a table by a column (e.g. date) so a query reads only the
  relevant slice.
- **Clustering** — Sorts data within partitions so filters/joins are faster.

### Steps (story) — `big_query.sql`
1. **External table** points BigQuery at taxi CSVs in a GCS bucket.
2. Create a normal table from it.
3. Create a **partitioned** table by pickup date. Demo: a date-filtered query scans **1.6 GB
   unpartitioned vs ~106 MB partitioned** — same answer, ~15x cheaper. This is the key lesson.
4. Add **clustering** by VendorID for even faster filtered queries.
5. **BigQuery ML** (`big_query_ml.sql`) — train a machine-learning model with pure SQL
   (`CREATE MODEL`), no Python needed.

### Real-world use
**Core analytics-engineering knowledge.** You'll write SQL in BigQuery/Snowflake/Redshift daily.
Understanding partitioning & clustering = **lower cloud bills and faster dashboards**.

---

## Module 4 — Analytics Engineering with dbt (YOUR main job)

**Goal:** Turn raw warehouse tables into clean, tested, documented, business-ready tables using
software-engineering best practices on SQL.

### Tools
- **Analytics Engineer** — The role between data engineer (builds pipes) and data analyst (makes
  dashboards). You own the **transformation layer**.
- **dbt (data build tool)** — Write transformations as `SELECT` statements (**models**); dbt
  handles dependencies, building, testing, and docs. Brings version control + testing +
  modularity to SQL.
- **dbt Core vs dbt Cloud** — Core is the free CLI; Cloud is the paid hosted IDE + scheduler.
- **DuckDB / BigQuery** — Where dbt runs the SQL. DuckDB = tiny local warehouse for practice;
  BigQuery = the cloud.

### The project structure (`dbt_project.yml`)
- **`models/`** — all SQL transformations, in 3 layers:
  - **staging/** -> light cleaning, renaming. Materialized as **views** (cheap).
  - **intermediate/** -> joins/unions/heavy logic. Materialized as **tables**.
  - **marts/** -> final business tables. Materialized as **tables**. Only these are exposed to BI.
- **seeds/** — small CSVs loaded as tables (e.g. `taxi_zone_lookup.csv`).
- **macros/** — reusable SQL snippets in **Jinja** (e.g. `safe_cast.sql` uses BigQuery's
  `safe_cast` but plain `cast` on DuckDB, so one codebase runs on multiple databases).
- **tests/** — SQL assertions for custom business rules.
- **snapshots/** — capture history of a source column that overwrites itself.
- **packages.yml** — reusable libraries (`dbt_utils`, `codegen`).
- **vars** — e.g. `dev_start_date` to develop on a small sample, full data in prod.

### Hands-on: building the star schema, step by step

**Step 0 — Sources (`models/staging/sources.yml`)** declare raw tables once; reference them with
`{{ source('staging','green_tripdata') }}`. **`source()` = raw data outside dbt.**
```yaml
sources:
  - name: staging
    database: taxi_rides_ny   # GCP project (BigQuery) or DB name (DuckDB)
    schema: main              # BigQuery dataset / DuckDB schema
    tables:
      - name: green_tripdata
      - name: yellow_tripdata
```

**Step 1 — Staging (`stg_green_tripdata.sql`)** = a **1:1 clean copy**: rename, cast types, order
logically (IDs -> timestamps -> trip info -> payment). Materialized as a **view**.
```sql
with tripdata as (
    select * from {{ source('staging','green_tripdata') }}
    where vendorid is not null
),
renamed as (
    select
        cast(vendorid as integer) as vendor_id,
        cast(lpep_pickup_datetime as timestamp) as pickup_datetime,
        cast(passenger_count as integer) as passenger_count,
        cast(trip_distance as numeric) as trip_distance,
        cast(total_amount as numeric) as total_amount,
        {{ get_payment_type_description('payment_type') }} as payment_type_description
    from tripdata
)
select * from renamed
```
The **macro** `get_payment_type_description` turns code `1` -> `'Credit card'`, defined once and
reused.

**Step 2 — Business context.** Yellow & green have different columns: green has `trip_type` and
`ehail_fee`, yellow doesn't (yellow cabs are street-hail-only by NYC law). In
`stg_yellow_tripdata.sql` you hard-code `cast(1 as integer) as trip_type` and
`cast(0 as numeric) as ehail_fee`. **This is the AE skill** — encoding business meaning, not just
SQL.

**Step 3 — Intermediate (`int_trips_unioned.sql`)** combines the two. It uses **`ref()`** (reads
other dbt models), which also auto-builds the dependency graph so dbt knows run order.
```sql
with green_data as (
    select *, 'Green' as service_type from {{ ref('stg_green_tripdata') }}
),
yellow_data as (
    select *, 'Yellow' as service_type from {{ ref('stg_yellow_tripdata') }}
)
select * from green_data
union all
select * from yellow_data
```

**Step 4 — Marts (the star schema).** Only marts are exposed to dashboards:
- **`dim_zones`** (dimension) — zone attributes, built from the `taxi_zone_lookup` seed.
- **`fct_trips`** (fact) — one row per trip, joins `int_trips_unioned` to `dim_zones`.
- **`fct_monthly_zone_revenue`** — the report: revenue per zone per month.

Now "how many trips?" = `COUNT(*)` on `fct_trips`. Simple, fast, trustworthy.

**Step 5 — Tests.** Five types; the 4 built-in **generic tests** (in YAML) are the workhorses:
```yaml
models:
  - name: stg_green_tripdata
    columns:
      - name: tripid
        tests: [unique, not_null]
      - name: payment_type
        tests:
          - accepted_values: { values: [1,2,3,4,5,6] }
      - name: pickup_locationid
        tests:
          - relationships: { to: ref('dim_zones'), field: locationid }
```
Plus **singular tests** (a SQL file that returns "bad" rows — any row = fail), **source
freshness** (is data stale?), **unit tests** (test logic with mock rows), and **model contracts**
(block the build if output shape is wrong).

**Step 6 — Document & build.** `dbt docs generate` produces a website with every column plus a
**lineage graph** (source -> staging -> int -> mart). Commands run in dependency order:
```
dbt deps   ->  dbt seed   ->   dbt run    ->    dbt test
(packages)    (load CSVs)   (build models)   (verify quality)
              -----------  dbt build  -----------
                       (does all of the above)
```

### Mental model
```
sources.yml          stg_*  (views)         int_*  (table)        marts: dim_*/fct_* (tables)
raw tables    --->   clean & cast    --->   union/join     --->   star schema for BI
   source()              ref()                 ref()                 ref()
```

### Real-world use
**This IS the analytics-engineer job.** Almost every modern data team uses dbt. The
staging->marts layering, testing, docs, and lineage are exactly what you'll do and what
interviews ask about. Spend the most time here.

---

## Module 5 — Data Platforms with Bruin (The all-in-one alternative)

**Goal:** Show one tool that does ingestion + transformation + quality + deployment together.

- **Bruin** — An end-to-end framework where one project loads data, transforms it (SQL/Python
  "assets"), runs quality checks, and deploys to BigQuery — combining what Modules 2-4 did
  separately. Has an MCP integration so AI assistants can work with it too.

**Steps:** create a **project** -> a **pipeline** -> define **assets** (a table + its SQL + its
quality checks) -> use **variables** for environments -> run via Bruin commands -> deploy to
Bruin Cloud or BigQuery.

**Real-world use:** Shows the landscape isn't just dbt+Airflow. Some companies adopt integrated
platforms. Good to recognize, but dbt is the bigger interview topic.

---

## Module 6 — Batch Processing with Apache Spark (When data is too big)

**Goal:** Process data too large for one machine by spreading it across many machines.

### Tools
- **Batch processing** — Crunching a big chunk of data on a schedule (e.g. all of yesterday's
  rides at 2 AM).
- **Apache Spark** — Splits data + computation across a **cluster** and runs in parallel.
  **PySpark** is its Python API.
- **DataFrame** — A distributed table you manipulate with code or SQL.
- **Parquet** — A compressed, columnar file format Spark loves (much faster than CSV).
- **RDD** — The low-level building block under DataFrames (rarely used directly now).

### Steps (story) — `06_spark_sql.py`
1. **Create a `SparkSession`** — entry point to Spark.
2. **Read** green & yellow **Parquet** files into DataFrames.
3. **Rename columns** so they match, select common columns, add a `service_type` label.
4. **`unionAll`** combines both into one dataset.
5. **Register as temp table** and run **Spark SQL** to aggregate (revenue per zone/month).
6. **Write results** to Parquet/GCS. Course also covers clusters (**YARN**), **GCS**, and
   **BigQuery**.
7. **GroupBy & Joins internals** teach why some ops are slow — they cause a **shuffle** (moving
   data between machines).

### Real-world use
Big companies use Spark (or Databricks/EMR/Dataproc) for terabyte-scale jobs. As an AE you may
not write Spark daily, but you'll **read tables Spark produced** and need to understand partitions
and shuffles.

---

## Module 7 — Streaming with Kafka/Flink (Data in real time)

**Goal:** Process events **the moment they happen** instead of waiting for a nightly batch.

### Tools
- **Streaming** — Continuous processing of events as they arrive, vs batch's "wait and process a
  pile."
- **Kafka** — A "message broker": producers publish messages to **topics**, consumers read them.
  **Redpanda** (used here) is a lighter, drop-in Kafka replacement (C++, no Java/ZooKeeper).
- **Producer / Consumer** — A producer sends messages in; a consumer reads them out.
- **Flink (PyFlink)** — A stream-processing engine for live transformations/aggregations.
- **Avro / Schema management** — Defines and enforces message structure so producers/consumers
  agree.

### Steps (story) — workshop builds `Producer -> Kafka -> Flink -> PostgreSQL`
1. Start **Redpanda** (Kafka broker) in Docker.
2. A **Python producer** reads taxi rows and sends each as a JSON message (`models.py` defines
   the `Ride` shape + serialization).
3. Messages land in a Kafka **topic**.
4. **Flink** consumes the stream and processes/aggregates in real time.
5. Results are written to **PostgreSQL** for querying.

### Real-world use
Streaming powers fraud detection, live dashboards, recommendations. Kafka is everywhere. As an AE
you mostly consume the *output* of streaming systems, but the batch-vs-streaming distinction is a
common interview question.

---

## Final Project & Cohorts

- **`projects/`** — Build your *own* end-to-end pipeline (dataset -> ingest -> warehouse -> dbt
  transform -> dashboard), peer-reviewed. This is your **portfolio piece**.
- **`cohorts/2022-2026/`** — Homework, links, and materials per yearly run. **`cohorts/2026/`** is
  current; workshops (like dlt) live there.

---

## How to Study This for an Analytics Engineer Career

| Priority | Module | Why |
|---|---|---|
| Must master | **4 (dbt)** + **3 (BigQuery/SQL)** | This *is* the job |
| Important | **2 (orchestration)** + **1 (Docker/Terraform)** | You'll run & deploy pipelines |
| Know the concepts | **6 (Spark)** + **7 (Kafka)** | You consume their outputs; common interview topics |
| Awareness | **5 (Bruin)** + **dlt** | Modern landscape, nice to mention |
| Do it | **Final Project** | Your portfolio & proof of skill |

**One-sentence story:** Raw taxi files come off the internet -> Docker/Terraform set up the
environment -> Kestra/dlt ingest them on a schedule -> BigQuery stores them cheaply -> dbt
transforms them into clean, tested, documented business tables (your job) -> Spark handles the
giant batches and Kafka/Flink handle the live ones -> and your final project proves you can do the
whole thing yourself.
