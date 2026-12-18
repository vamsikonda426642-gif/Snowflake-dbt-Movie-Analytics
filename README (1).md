# Movie Analytics Data Pipeline | Snowflake & dbt

![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8?logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-Analytics%20Engineering-FF694A?logo=dbt&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS%20S3-Data%20Lake-569A31?logo=amazons3&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Data%20Transformation-4479A1)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Facts%20%26%20Dimensions-5965A8)

An ELT (Extract, Load, Transform) project designed to ingest MovieLens movie, rating and tag data from Amazon S3 into Snowflake and transform it with dbt into analytics-ready dimensional tables. The project is configured under the dbt name `netflix`, while its underlying dataset and Snowflake database are MovieLens.

> **Scope:** This README is based on the supplied Snowflake SQL script, dbt project configuration, source definitions, model documentation/tests and package configuration. The dbt model SQL files and source CSVs were not supplied for review. The architecture and model relationships below describe the documented design; execution and model logic have not been independently verified.

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Data Sources](#data-sources)
- [Data Modeling](#data-modeling)
- [Project Structure](#project-structure)
- [Data Pipeline Workflow](#data-pipeline-workflow)
- [Installation and Configuration](#installation-and-configuration)
- [Run the Project](#run-the-project)
- [Data Quality and Testing](#data-quality-and-testing)
- [Example Analytics](#example-analytics)
- [Security and Operational Considerations](#security-and-operational-considerations)
- [Future Enhancements](#future-enhancements)

## Project Overview

Movie rating, tagging and metadata files contain information that can be used to understand user preferences, movie popularity, genre trends and tag relevance. Instead of querying individual CSV files directly, this project centralizes the source data in Snowflake and defines a reusable transformation and testing framework using dbt.

### Objectives

- Ingest six CSV datasets from Amazon S3 through a Snowflake external stage.
- Maintain a dedicated raw data layer in the `MOVIELENS.RAW` schema.
- Apply SQL-based transformations and reusable dbt models.
- Build a dimensional model for movie ratings and genome tag relevance.
- Establish automated data quality checks and model documentation.
- Prepare curated data for BI reporting, exploratory analytics and downstream recommendation use cases.

### Business Use Cases

- Identify highly rated and frequently rated movies.
- Analyze movie popularity based on user rating activity.
- Explore user engagement across movie ratings and tags.
- Analyze movie genres and tag-based associations.
- Use genome relevance scores to discover similar movie characteristics.

The project prepares data for these use cases; no recommendation algorithm or dashboard is included in the reviewed files.

## Architecture

```mermaid
flowchart LR
    A["MovieLens CSV files"] --> B["Amazon S3<br/>netflixmoviedata"]
    B --> C["Snowflake external stage<br/>NETFLIXSTAGE"]
    C -->|COPY INTO| D["Snowflake RAW layer<br/>6 raw tables"]
    D --> E["dbt source and transformation layer<br/>SQL models / views"]
    E --> F["Dimension tables<br/>Movies, Users, Genome Tags"]
    E --> G["Fact tables<br/>Ratings, Genome Scores"]
    F --> H["Curated analytics layer"]
    G --> H
    H --> I["SQL analytics / BI / downstream consumers"]
    J["dbt tests and documentation"] -.-> F
    J -.-> G
```

This is an **ELT architecture**: Snowflake loads the original data first; dbt then orchestrates SQL transformations executed inside Snowflake. The view-based transformation layer and table-based dimensions/facts follow the materialization configuration. The downstream BI layer is a potential consumer, not an implemented dashboard.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Amazon S3 | Cloud storage for MovieLens CSV source files |
| Snowflake | Cloud data warehouse, external stage, ingestion, storage and SQL execution |
| Snowflake SQL | Role setup, raw table creation, `COPY INTO` and analytics |
| dbt Core / dbt-snowflake | SQL transformation, model dependencies, tests and documentation |
| dbt-utils 1.3.0 | Declared package for reusable analytics engineering utilities |
| Python / virtual environment | Local dbt installation and dependency isolation |
| YAML | Project configuration, source mapping, model descriptions and tests |
| Git / GitHub | Source control and project documentation |

The supplied setup notes specify `dbt-snowflake==1.9.0`. The dbt project version is `1.0.0`.

## Data Sources

The source mapping defines six tables in the Snowflake `RAW` schema. Each logical dbt source name maps to the corresponding physical Snowflake table.

| Source CSV | dbt source name | Snowflake raw table | Source content |
| --- | --- | --- | --- |
| `movies.csv` | `r_movies` | `RAW_MOVIES` | Movie ID, title, genres |
| `ratings.csv` | `r_ratings` | `RAW_RATINGS` | User ID, movie ID, rating, timestamp |
| `tags.csv` | `r_tags` | `RAW_TAGS` | User ID, movie ID, user tag, timestamp |
| `genome-tags.csv` | `r_genome_tags` | `RAW_GENOME_TAGS` | Tag ID, tag description |
| `genome-scores.csv` | `r_genome_scores` | `RAW_GENOME_SCORES` | Movie ID, tag ID, relevance score |
| `links.csv` | `r_links` | `RAW_LINKS` | MovieLens, IMDb and TMDb identifiers |

Official dataset information: [GroupLens MovieLens Datasets](https://grouplens.org/datasets/movielens/). Select a dataset release that includes all six expected CSV files and follow its applicable license. The exact release and record counts are not specified in the supplied configuration.

## Data Modeling

The dbt project is configured to materialize models as views by default and models located in the `models/dim/` and `models/fct/` directories as physical tables. The reviewed schema documentation describes five curated models.

### Dimension Tables

| Model | Intended grain | Documented attributes |
| --- | --- | --- |
| `dim_movies` | One row per movie | `movie_id`, `movie_title`, `genre_array`, `genres` |
| `dim_users` | One row per distinct user from ratings and tags | `user_id` |
| `dim_genome_tags` | One row per genome tag | `tag_id`, `tag_name` |

### Fact Tables

| Model | Intended grain | Documented attributes |
| --- | --- | --- |
| `fct_ratings` | One row per source rating event | `user_id`, `movie_id`, `rating`, `rating_timestamp` |
| `fct_genome_scores` | One row per movie and genome tag association | `movie_id`, `tag_id`, `relevance_score` |

### Dimensional Model

```mermaid
erDiagram
    DIM_USERS ||--o{ FCT_RATINGS : user_id
    DIM_MOVIES ||--o{ FCT_RATINGS : movie_id
    DIM_MOVIES ||--o{ FCT_GENOME_SCORES : movie_id
    DIM_GENOME_TAGS ||--o{ FCT_GENOME_SCORES : tag_id

    DIM_USERS {
        int user_id PK
    }
    DIM_MOVIES {
        int movie_id PK
        string movie_title
        array genre_array
        string genres
    }
    FCT_RATINGS {
        int user_id FK
        int movie_id FK
        float rating
        bigint rating_timestamp
    }
    DIM_GENOME_TAGS {
        int tag_id PK
        string tag_name
    }
    FCT_GENOME_SCORES {
        int movie_id FK
        int tag_id FK
        float relevance_score
    }
```

The diagram represents intended logical keys and relationships, not verified database constraints. The only active relationship test in the supplied YAML checks `fct_ratings.movie_id` against `dim_movies.movie_id`. Primary-key uniqueness tests are commented out in the supplied configuration.

## Project Structure

The following is the recommended repository arrangement for the provided files and the model folders indicated by `dbt_project.yml`. Model SQL filenames are illustrative until the corresponding SQL files are added or confirmed.

```text
snowflake-dbt-movie-analytics/
├── .gitignore
├── README.md
├── Snowflake queries.sql
├── dbt_project.yml
├── packages.yml
├── models/
│   ├── sources.yml
│   ├── schema.yml
│   ├── staging/                    # proposed SQL view models
│   ├── dim/
│   │   ├── dim_movies.sql          # model SQL required
│   │   ├── dim_users.sql
│   │   └── dim_genome_tags.sql
│   └── fct/
│       ├── fct_ratings.sql
│       └── fct_genome_scores.sql
├── analyses/
├── macros/
├── seeds/
├── snapshots/
└── tests/
```

| Configuration | Responsibility |
| --- | --- |
| `Snowflake queries.sql` | Snowflake access setup, S3 stage, raw table creation and file ingestion; also contains separate local setup notes |
| `dbt_project.yml` | Project name, profile, directory paths and model materializations |
| `sources.yml` | Maps logical dbt sources to six physical Snowflake raw tables |
| `schema.yml` | Documents five models and defines column-level tests |
| `packages.yml` | Declares `dbt-labs/dbt_utils` version 1.3.0 |
| `.gitignore` | Ignores selected environment, credential, log and local files |

## Data Pipeline Workflow

### 1. Extract: Source files in Amazon S3

Place the required MovieLens CSV files in the authorized S3 bucket or prefix. Snowflake accesses the files through a named external stage, `NETFLIXSTAGE`.

### 2. Load: Snowflake raw ingestion

The provided SQL defines the `MOVIELENS` database, `RAW` schema, `COMPUTE_WH` warehouse, and `TRANSFORM` role. It creates the six raw tables and loads their CSV data using `COPY INTO`.

For example, after creating the authorized stage and target table:

```sql
USE DATABASE MOVIELENS;
USE SCHEMA RAW;
USE WAREHOUSE COMPUTE_WH;

COPY INTO RAW_MOVIES
FROM @NETFLIXSTAGE/movies.csv
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
    FIELD_OPTIONALLY_ENCLOSED_BY = '"'
);
```

The supplied ingestion uses CSV header skipping and optional double-quote enclosure. The tags load additionally specifies `ON_ERROR = 'CONTINUE'`; rejected rows must be reviewed rather than assumed to have loaded successfully.

### 3. Transform: dbt sources and models

The `sources.yml` configuration provides a logical interface to the raw source tables. A dbt model can reference them using:

```sql
SELECT
    movieId AS movie_id,
    title AS movie_title,
    genres
FROM {{ source('netflix', 'r_movies') }}
```

This is an illustrative transformation, not an extracted model file. Actual model SQL should implement the documented cleaning rules, genre-array derivation, distinct user consolidation and fact-table logic.

### 4. Build: Curated dimensional tables

Create the dimension and fact models using SQL and dbt's `ref()` function to establish dependencies where appropriate. The supplied configuration applies table materialization to the `dim` and `fct` folders.

```yaml
models:
  netflix:
    +materialized: view
    dim:
      +materialized: table
    fct:
      +materialized: table
```

### 5. Validate and document

dbt executes the configured data tests and generates project documentation, including available lineage derived from actual source and model references. The resulting tables can serve analytics and BI workloads.

## Installation and Configuration

### Prerequisites

- Python 3 and pip
- Snowflake account and authorized access to create/use the relevant resources
- Authorized AWS S3 bucket with the required MovieLens CSV files
- Git
- The complete dbt model SQL files in addition to the provided configuration files

### Step 1: Set up Snowflake and load source data

1. Create or select the `COMPUTE_WH` warehouse.
2. Create the `MOVIELENS` database and `RAW` schema.
3. Provision a dedicated dbt identity and the `TRANSFORM` role; assign the minimum permissions needed to read raw data and create models in the target schema.
4. Configure a Snowflake storage integration with authorized AWS access, and create the stage in the correct database and schema.
5. Create the raw tables and run the six `COPY INTO` operations from the supplied SQL.

**Do not execute the entire supplied SQL file unchanged.** It mixes SQL, shell commands and YAML notes, includes a hard-coded example password, defines the external stage twice, and uses `CREATE OR REPLACE TABLE` for raw tables. Separate the setup sections and review authentication, grants, stage configuration and replacement behavior first.

After a storage integration has been provisioned by your Snowflake/AWS administrator, a stage can be created using the following template:

```sql
CREATE STAGE IF NOT EXISTS MOVIELENS.RAW.NETFLIXSTAGE
    URL = 's3://<your-authorized-bucket>/<optional-prefix>/'
    STORAGE_INTEGRATION = <your_storage_integration>;
```

Replace all placeholders and configure the integration separately. Never commit AWS access keys.

### Step 2: Create a Python virtual environment

Run these commands from the repository root.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install dbt-snowflake==1.9.0
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install dbt-snowflake==1.9.0
```

### Step 3: Configure the dbt Snowflake profile

Create `profiles.yml` in the local dbt configuration directory (usually `~/.dbt/` on macOS/Linux or `%USERPROFILE%\.dbt\` on Windows). The profile name must match `netflix` in `dbt_project.yml`.

Example development profile using a separately provisioned Snowflake identity and key-pair authentication:

```yaml
netflix:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: "{{ env_var('SNOWFLAKE_ACCOUNT') }}"
      user: "{{ env_var('SNOWFLAKE_USER') }}"
      private_key_path: "{{ env_var('SNOWFLAKE_PRIVATE_KEY_PATH') }}"
      role: TRANSFORM
      database: MOVIELENS
      warehouse: COMPUTE_WH
      schema: ANALYTICS
      threads: 4
```

Set the environment variables to your authorized account identifier, user and local private-key path. Provision the corresponding public key on the Snowflake identity beforehand. If the key is encrypted, configure the adapter's private-key passphrase securely as appropriate for your environment. Ensure the target schema is accessible to the dbt role. `ANALYTICS` is a suggested target schema, not one defined by the supplied script. Do not commit the local profile or private key.

### Step 4: Confirm raw source mapping

The raw source definition uses the `netflix` logical source and the physical `raw` schema.

```yaml
version: 2

sources:
  - name: netflix
    database: MOVIELENS
    schema: raw
    tables:
      - name: r_movies
        identifier: raw_movies
      - name: r_ratings
        identifier: raw_ratings
```

The example shows two of the six source mappings. An explicit database is useful if your deployment targets another database; retain the other four mappings from the supplied file.

## Run the Project

Once Snowflake setup, source ingestion, profile configuration and the missing model SQL files are complete, execute these commands from the repository root:

```bash
# Install the dbt package declared in packages.yml
dbt deps

# Verify configuration and Snowflake connectivity
dbt debug

# Parse the project and validate references
dbt parse

# Compile the SQL models
dbt compile

# Build models and execute their associated tests
dbt build

# Generate and serve documentation
dbt docs generate
dbt docs serve
```

To run transformations or tests separately:

```bash
dbt run
dbt test
```

The current configuration defines facts as tables, not incremental models. No scheduling, CI/CD or deployment automation is implemented in the supplied files.

## Data Quality and Testing

The supplied `schema.yml` includes model and column descriptions and the following active tests.

| Model | Active validation |
| --- | --- |
| `dim_movies` | `movie_id` and `movie_title` are not null |
| `dim_users` | `user_id` is not null |
| `dim_genome_tags` | `tag_id` and `tag_name` are not null |
| `fct_ratings` | Non-null user ID, movie ID and rating; relationship from movie ID to `dim_movies.movie_id` |
| `fct_genome_scores` | Non-null movie ID, tag ID and relevance score |

### Recommended additional checks

- Enable `unique` tests on the three intended dimension primary keys after confirming their grain.
- Add fact-to-dimension relationships for ratings' user ID and genome scores' movie ID and tag ID.
- Validate relevance scores within the documented range of 0 to 1 and verify rating bounds against the selected dataset release.
- Validate uniqueness of movie/tag pairs in genome scores if the source grain supports it.
- Reconcile source CSV, loaded raw and transformed records with load/reject counts.
- Verify model output against source data and document deduplication rules.

The existing `dbt_utils` dependency can support additional tests when explicitly configured. No test results were supplied.

## Example Analytics

After the five documented models have been implemented and successfully built, the following Snowflake queries illustrate downstream analysis. These assume the curated tables are built in the suggested `MOVIELENS.ANALYTICS` schema.

### Top 10 movies by average rating

```sql
SELECT
    m.movie_id,
    m.movie_title,
    COUNT(*) AS total_ratings,
    ROUND(AVG(r.rating), 2) AS average_rating
FROM MOVIELENS.ANALYTICS.FCT_RATINGS AS r
JOIN MOVIELENS.ANALYTICS.DIM_MOVIES AS m
    ON r.movie_id = m.movie_id
GROUP BY m.movie_id, m.movie_title
HAVING COUNT(*) >= 100
ORDER BY average_rating DESC, total_ratings DESC, m.movie_id
LIMIT 10;
```

### Top genome tags by average recorded relevance

```sql
SELECT
    t.tag_id,
    t.tag_name,
    COUNT(DISTINCT s.movie_id) AS movies_with_scores,
    ROUND(AVG(s.relevance_score), 4) AS avg_relevance
FROM MOVIELENS.ANALYTICS.FCT_GENOME_SCORES AS s
JOIN MOVIELENS.ANALYTICS.DIM_GENOME_TAGS AS t
    ON s.tag_id = t.tag_id
GROUP BY t.tag_id, t.tag_name
ORDER BY avg_relevance DESC, movies_with_scores DESC, t.tag_id
LIMIT 10;
```

The second query measures recorded genome relevance rather than the number of user-assigned tags.

## Security and Operational Considerations

The project contains a role-based access setup and a local `.gitignore`. Before sharing or productionizing it:

- Remove the hard-coded sample password from the supplied setup script, and rotate it if it was ever used. Review Git history for any credentials previously committed.
- Use authorized storage integration instead of embedding S3 access keys in stage definitions.
- Replace the sample legacy-service/password setup with an approved authentication method for the dbt identity.
- Use administrator privileges only for provisioning; avoid broad `GRANT ALL` permissions for routine dbt execution.
- Deduplicate the stage definition and fully qualify the stage's database and schema.
- Avoid replacing existing raw tables during routine ingestion. Use a controlled, repeatable load strategy and review Snowflake load history and error counts.
- Split SQL setup/ingestion scripts from local shell and YAML configuration.
- Extend `.gitignore` to exclude generated artifacts and local credentials:

```gitignore
# dbt build artifacts
target/
dbt_packages/
logs/

# Local Python and credentials
venv/
.venv/
profiles.yml
.env
.env.*
*.pem
*.p8
*.key
*.pfx
```

Keep the supplied ignore entries as well. Ignoring a file does not remove data already committed to Git history.

## Future Enhancements

- Implement incremental ingestion and dbt incremental models for large, append-oriented rating datasets.
- Add a metadata-driven ingestion process and automated source-to-target reconciliation.
- Introduce environment-specific Snowflake roles, warehouses and dbt targets for development, testing and production.
- Configure CI/CD using GitHub Actions to run compilation, build and data tests.
- Implement source freshness checks once suitable load timestamps or metadata are available.
- Expand curated marts for genre analysis, user engagement and movie popularity.
- Integrate Snowflake with Power BI for interactive movie analytics dashboards.
- Add observability, alerting and cost monitoring for production workloads.

---

**Project:** MovieLens Analytics Engineering Pipeline  
**Author:** Vamsi Konda  
**Core skills:** Snowflake · dbt · AWS S3 · SQL · ELT · Dimensional Modeling · Data Quality · Analytics Engineering
