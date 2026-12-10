# GastroFlow AI Data Platform

An end-to-end restaurant data platform on Google Cloud. It turns seven CSV files
into analytics tables, then adds AI features: review enrichment, text-to-SQL and
a review chatbot (RAG).

**Stack:** Python · Cloud Storage · BigQuery · dbt · Airflow (Cloud Composer) ·
Terraform · Gemini API · Streamlit

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Project structure](#project-structure)
- [Walkthrough](#walkthrough)
- [Costs](#costs)
- [Tests](#tests)
- [Troubleshooting](#troubleshooting)
- [Limitations and security](#limitations-and-security)

## Overview

Restaurant activity is spread across separate files: restaurants, menus, food,
users, orders, order items and reviews. GastroFlow brings them together to follow
sales, restaurant performance, deliveries and customer feedback.

| Layer | What it does |
|---|---|
| Collect | Uploads the CSV files to Cloud Storage and loads them into BigQuery |
| Transform | Cleans and models the data with dbt |
| Orchestrate | Runs the pipeline with Airflow on Cloud Composer |
| AI | Labels reviews, answers data questions and chats with reviews |
| Infrastructure | Creates the Google Cloud resources with Terraform |

## Architecture
 <img src="docs/images/gastroflow-architecture.png" alt="Architecture of the GastroFlow platform on Google Cloud" width="600">

 
```mermaid
flowchart TD
    CSV[7 CSV files] -->|Python upload| GCS[Cloud Storage data lake]
    GCS -->|BigQuery load job| RAW[gastroflow_raw]
    RAW -->|dbt| STG[gastroflow_staging]
    STG -->|dbt| MARTS[gastroflow_marts]
    STG -->|dbt snapshot| SNAP[gastroflow_snapshots]
    RAW -->|Gemini enrichment| AI[gastroflow_ai]
    AI -->|dbt AI mart| MARTS
    MARTS --> T2S[Text-to-SQL app]
    STG --> RAG[Review chat app]
```

The layers follow a Medallion-like pattern: **raw** (Bronze), **staging**
(Silver) and **marts** (Gold).

## Data model

**Raw:** every column is loaded as `STRING`. Each load **replaces** the table.

**Staging:** views that clean and prepare the raw data.

**Marts:** a star-style model.

| Type | Models |
|---|---|
| Dimensions | `dim_customers`, `dim_restaurants`, `dim_food`, `dim_date` |
| Facts (incremental, `merge`) | `fct_orders`, `fct_order_items` |
| Analytics | `mart_daily_city_revenune`, `mart_monthly_city_sales`, `mart_restaurant_performance`, `mart_food_performance`, `mart_customer_order_summary`, `mart_delivery_sla` |
| AI | `mart_review_insights` |

**Snapshots:** `snap_orders` and `snap_restaurants` use the dbt `check` strategy.
They keep an earlier version when a tracked value changes between snapshot runs.

## Project structure

```text
GastroFlow/
├── airflow/
│   ├── dags/
│   │   ├── gastroflow_full_pipeline.py     pipeline without AI
│   │   └── gastroflow_full_pipline_ai.py   pipeline with AI
│   └── dbt/profiles.yml.example            dbt profile template
├── ai/                                     review labels, Gemini client, SQL checks
├── app/
│   ├── rag_chat.py                         review chat
│   └── text_to_sql.py                      questions to SQL
├── collect/                                upload and load code, with tests
├── transformation/
│   ├── models/staging/                     cleaned views
│   ├── models/marts/                       dimensions, facts, analytics
│   ├── snapshots/                          change history
│   └── tests/                              data tests
├── terraform/                              Google Cloud infrastructure
├── docs/                                   data dictionary and screenshots
├── .env.example
├── requirements.txt
└── README.md
```

## Walkthrough

Follow the steps in order. Each one ends with a **checkpoint**: confirm it before
you continue. Commands are for **Windows PowerShell**, run from the project's main
folder.

In a new terminal, activate `.venv` again. For commands that use `$PROJECT_ID`, set
it again as in Step 3.

| Step | Goal | Uses |
|---|---|---|
| [1](#step-1-check-the-requirements) | Check the requirements | |
| [2](#step-2-clone-and-install) | Clone and install | |
| [3](#step-3-prepare-google-cloud) | Prepare Google Cloud | Google Cloud |
| [4](#step-4-configure-the-project) | Configure the project | |
| [5](#step-5-create-the-infrastructure) | Create the infrastructure | Google Cloud |
| [6](#step-6-upload-the-data) | Upload the data | Cloud Storage |
| [7](#step-7-run-the-pipeline) | Run the pipeline: **on your computer or on Composer** | BigQuery, Composer |
| [8](#step-8-label-reviews-with-gemini) | Label reviews with Gemini | Gemini, BigQuery |
| [9](#step-9-ask-your-data-questions-text-to-sql) | Text-to-SQL app | Gemini, BigQuery |
| [10](#step-10-chat-with-the-reviews-rag) | Review chat app | Gemini, BigQuery |
| [11](#step-11-turn-composer-off) | Turn Composer off | |

### Step 1: Check the requirements

- Git, a Python version supported by dbt, Terraform 1.6+ and Google Cloud CLI
- A Google Cloud project with billing enabled, where you can create resources and
  IAM roles
- A Gemini API key from Google AI Studio (only for the AI features)
- The seven source CSV files, which are **not** in this repository

**Checkpoint:** each command prints a version.

```powershell
git --version
python --version
terraform -version
gcloud --version
```

### Step 2: Clone and install

```powershell
git clone https://github.com/Ilhamelgharbi/GastroFlow-AI-Powered-Restaurant-Data-Platform.git
cd GastroFlow-AI-Powered-Restaurant-Data-Platform
git switch develop

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt -r app/requirements.txt
```

**Checkpoint:** `dbt --version` lists the `bigquery` plugin.

### Step 3: Prepare Google Cloud

Do this once per project. The state bucket name must be globally unique.

```powershell
$PROJECT_ID = "YOUR_PROJECT_ID"
$REGION = "europe-west1"
$STATE_BUCKET = "$PROJECT_ID-tfstate"

gcloud auth login
gcloud config set project $PROJECT_ID
gcloud auth application-default login
gcloud auth application-default set-quota-project $PROJECT_ID
gcloud services enable serviceusage.googleapis.com cloudresourcemanager.googleapis.com
gcloud storage buckets create "gs://$STATE_BUCKET" --location=$REGION --uniform-bucket-level-access
gcloud storage buckets update "gs://$STATE_BUCKET" --versioning
```

**Checkpoint:** `gcloud storage ls` lists your state bucket.

### Step 4: Configure the project

You edit two local files. **Neither goes to Git.**

#### `.env` — code on your computer

```powershell
Copy-Item .env.example .env
notepad .env
```

```dotenv
GCP_PROJECT_ID=YOUR_PROJECT_ID
GCP_REGION=europe-west1
GCS_BUCKET=YOUR_PROJECT_ID-gastroflow-lake
GASTROFLOW_AI_MAX_COMMENTS=20
GASTROFLOW_GEMINI_API_KEY=
```

| Variable | Purpose |
|---|---|
| `GCP_PROJECT_ID` | Your Google Cloud project |
| `GCP_REGION` | Region for local dbt |
| `GCS_BUCKET` | Data lake bucket (name built by Terraform) |
| `GASTROFLOW_AI_MAX_COMMENTS` | Maximum distinct comments per enrichment run. Without it, the cap is 2000 |
| `GASTROFLOW_GEMINI_API_KEY` | Key for all Gemini calls |

Dataset names, the `raw/` prefix and model names have defaults.

`dbt` and `ai.enrich_reviews` don't read `.env` by themselves. Load it in **each
new terminal** (values without quotes or end-of-line comments):

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#=]+=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item -Path "Env:$($name.Trim())" -Value $value.Trim()
}
```

#### `terraform/terraform.tfvars` — infrastructure

```powershell
Copy-Item terraform\terraform.tfvars.example terraform\terraform.tfvars
notepad terraform\terraform.tfvars
```

```hcl
project_id      = "YOUR_PROJECT_ID"
region          = "europe-west1"
prefix          = "gastroflow"   # keep this value: some AI code expects it
force_destroy   = false
enable_composer = false

# Needed when Composer is enabled. Use a version available in your region.
composer_image_version = "composer-3-airflow-2.11.1-build.27"

# AI on Composer
gastroflow_enable_ai = "false"
gemini_api_key       = ""
```

BigQuery, Cloud Storage, dbt and Terraform use your Google sign-in. The API key is
only for Gemini.

> `terraform.tfvars.example` may contain sample AI values. Set them as shown above.

**Checkpoint:** `git status --short` shows neither `.env` nor `terraform.tfvars`.

### Step 5: Create the infrastructure

```powershell
terraform -chdir=terraform init -reconfigure -backend-config="bucket=$STATE_BUCKET"
terraform -chdir=terraform plan -out=tfplan
terraform -chdir=terraform apply tfplan
```

Read the plan before applying. With Composer off, it creates the data lake,
BigQuery datasets, service accounts and permissions, and enables the APIs.

> Already deployed? Keep your **existing** state bucket and backend settings.
> Different ones make Terraform think nothing exists.

**Checkpoint:** the apply ends with `Apply complete!`. This shows your bucket and
dataset names:

```powershell
terraform -chdir=terraform output
```

### Step 6: Upload the data

Place the files like this:

```text
data/sample/food/food.csv
data/sample/menu/menu.csv
data/sample/restaurants/restaurants.csv
data/sample/users/users.csv
data/sample/reviews/reviews.csv
data/sample/orders/orders.csv
data/sample/order_items/order_items.csv
```

Load `.env` in your terminal (Step 4), then upload:

```powershell
python -m collect.upload_to_gcs
```

This replaces files with the same names in Cloud Storage.

**Checkpoint:** you see the seven files in Cloud Storage.

```powershell
gcloud storage ls -r "gs://$env:GCS_BUCKET/raw/"
```

### Step 7: Run the pipeline

Choose **one** option.

#### Option A: on your computer

```powershell
python -m collect.load_to_bigquery

New-Item -ItemType Directory -Force "$HOME\.dbt-gastroflow" | Out-Null
Copy-Item airflow\dbt\profiles.yml.example "$HOME\.dbt-gastroflow\profiles.yml"

dbt debug --project-dir transformation --profiles-dir "$HOME\.dbt-gastroflow"
dbt build --project-dir transformation --profiles-dir "$HOME\.dbt-gastroflow" --select staging marts --exclude tag:ai
dbt snapshot --project-dir transformation --profiles-dir "$HOME\.dbt-gastroflow" --select snap_restaurants snap_orders
```

**Checkpoint:** dbt finishes with `ERROR=0`, and BigQuery shows tables in
`gastroflow_marts` and `gastroflow_snapshots`.

#### Option B: on Cloud Composer

> **Composer costs money while it exists, even if no DAG runs.**

1. In `terraform.tfvars`, set `enable_composer = true`.
2. Plan, **read the plan**, then apply:

```powershell
terraform -chdir=terraform plan -out=tfplan
terraform -chdir=terraform apply tfplan
```

3. Check for errors and get the Airflow link:

```powershell
gcloud composer environments run gastroflow-composer --project=$PROJECT_ID --location=europe-west1 dags list-import-errors
terraform -chdir=terraform output composer_airflow_uri
```

4. In the Airflow UI, unpause one DAG and trigger it.

##### The two DAGs

Both are manual. Both start from files **already in Cloud Storage**, and
**replace all seven raw tables**.

| DAG ID | Flow |
|---|---|
| `gastroflow_full_pipeline` | check files → load → staging → marts → snapshots |
| `gastroflow_full_pipeline_ai` | check files → load → staging → marts → Gemini enrichment → AI mart → snapshots |

The file check stops the run if a source file is missing or empty. It doesn't
check that the data is complete.

##### AI on Composer

| Setting | Where | Default |
|---|---|---|
| `gastroflow_enable_ai` | `terraform/terraform.tfvars` | `"false"` |
| `GASTROFLOW_AI_MAX_COMMENTS` | `terraform/composer.tf` | `"20"` |
| `gemini_api_key` | `terraform/terraform.tfvars` | empty |

To use AI, add your key, set `gastroflow_enable_ai = "true"`, then plan and
apply. With AI off, the enrichment and AI mart tasks print `SKIP`.

**Checkpoint:** all tasks are green. This is a successful run of
`gastroflow_full_pipeline_ai`:

![Successful run of the AI DAG in Airflow](docs/images/airflow-ai-dag.png)

A green task doesn't always mean AI ran: with AI off, the two AI tasks print
`SKIP` and still succeed. Check their logs. If a task fails, open its log and fix
the first red task.

### Step 8: Label reviews with Gemini

Steps 8 to 10 run on your computer and don't need Composer. Finish Step 7 first,
and load `.env` in your terminal. If the AI DAG already labelled your reviews, you
can skip this step.

Adds sentiment, topic and key issue to review comments. Each **distinct** comment
is classified once, and the result is reused for every matching review.

```powershell
python -m ai.enrich_reviews --dry-run     # count and estimate, no Gemini calls
python -m ai.enrich_reviews --limit 20    # classify up to 20 comments
```

Then build the AI mart:

```powershell
dbt build --project-dir transformation --profiles-dir "$HOME\.dbt-gastroflow" --select mart_review_insights --vars '{enable_ai: true}'
```

The AI mart covers only reviews whose comments have been classified. The dry run
still queries BigQuery and creates the cache table if it is missing.

**Checkpoint:** BigQuery shows rows in `gastroflow_ai.review_enriched` and
`gastroflow_marts.mart_review_insights`.

### Step 9: Ask your data questions (text-to-SQL)

Ask a question in English. Gemini writes the SQL, basic safety checks run, and
BigQuery executes it on the marts. The app shows the SQL it generated.

```powershell
streamlit run app/text_to_sql.py
```

Try an example from the sidebar, such as *Top 10 cities by GMV*. In this run, the
question compared customer age groups:

![Text-to-SQL app showing the generated SQL and results](docs/images/text-to-sql.png)

**Checkpoint:** the app shows SQL and a result table. **Read the SQL**: a query can
run successfully and still not answer your question.

### Step 10: Chat with the reviews (RAG)

The app finds the comments closest to your question and asks Gemini to answer using
them.

```powershell
streamlit run app/rag_chat.py
```

Try: *What are the most common complaints about delivery?*

![Review chat app showing an answer and its source comments](docs/images/review-chat.png)

By default, it searches only the **20 most frequent comments** (`MAX_COMMENTS` in
`app/rag_chat.py`) to keep costs low. It retrieves the 5 closest to your question.

> **Read answers with care.** The app doesn't filter by date. The screenshot asks
> about "today", but the review counts are not limited to today. The answer also
> isn't a full ranking of all complaints.

Embeddings are saved in `review_embeddings.parquet`. Delete that file after
changing the limit or the reviews.

**Checkpoint:** open the expander and check that the source comments support the
answer.

### Step 11: Turn Composer off

Skip this step if you never enabled Composer.

1. Make sure no DAG is running, and save any logs you need.
2. Set `enable_composer = false`.
3. Run `plan` and confirm that **only Composer resources** will be destroyed.
4. Apply, then check that no environment is left:

```powershell
terraform -chdir=terraform plan -out=tfplan
# Read the plan, then run the next line
terraform -chdir=terraform apply tfplan
gcloud composer environments list --project=$PROJECT_ID --locations=europe-west1
```

A Composer bucket may remain. Delete only that one; **keep the data lake and
Terraform state buckets**.

Example of a completed run. Your resource count may differ:

![Terraform apply output after destroying Composer resources](docs/images/composer-destroy.png)

**Checkpoint:** the list command shows no environment.

## Costs

| Source | How to control it |
|---|---|
| Cloud Composer | Turn it off when you finish |
| BigQuery and Cloud Storage | Run pipelines only when needed |
| Gemini enrichment | Dry run first and keep the comment limit low. Retries can add calls |
| Apps | Each question calls Gemini; text-to-SQL also runs a BigQuery query (10 GB billing cap per query by default) |

Set a budget alert in Google Cloud. An alert doesn't stop spending. The Google
Cloud $300 welcome credit doesn't pay for Gemini API usage through AI Studio; see
the [free trial terms](https://docs.cloud.google.com/free/docs/free-cloud-features).

## Tests

```powershell
python -m pytest collect/tests ai/tests
```

One test, which checks the CSV headers, needs the files in `data/sample/`. dbt
data tests run during `dbt build`.

## Troubleshooting

| Problem | What to check |
|---|---|
| `GASTROFLOW_GEMINI_API_KEY is not configured` | Add it to `.env`; for enrichment, load `.env` in the terminal |
| Google credentials error | Run `gcloud auth application-default login` |
| Missing project or bucket variable | Check `.env` and load it again |
| Terraform wants to create resources that exist | Check the state bucket used by `terraform init` |
| DAG not visible | Wait a few minutes, then run `dags list-import-errors` |
| `check_gcs_files` fails | Upload the missing files to `raw/<table>/<table>.csv` |
| Gemini model not found | Check current model names in the Gemini API documentation |
| RAG still uses old comments | Delete `review_embeddings.parquet` |

## Limitations and security

- **Text-to-SQL safety is basic and can be bypassed**, for example by `SELECT *`
  on a table containing emails. Run the app only for yourself. Stronger protection
  needs restricted BigQuery permissions, a table allowlist and no personal data in
  the marts.
- **The Composer API key is not stored in Secret Manager.** It can be read in the
  Terraform state, saved plans and Composer settings.
- **Incremental facts use a timestamp watermark**, so later updates to older
  orders can be missed.
- Raw loads replace tables, DAGs are triggered manually and there is no CI
  pipeline.
- **Use synthetic data only.** The users file has `email` and `password` columns.
- Never commit `.env`, `terraform.tfvars`, plan files, keys or source data.
