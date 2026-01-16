# Environmental Monitoring Data - WR Project Overview

## Table of Contents

1. [Project Summary](#project-summary)
2. [Architecture](#architecture)
3. [Code Structure](#code-structure)
4. [Data Workflow](#data-workflow)
5. [Environment Configuration](#environment-configuration)
6. [Search & Download](#search--download)

---

## Project Summary

The Environmental Monitoring Data - WR (nr-enmods-wr) project is a full-stack application that manages environmental sampling observations and provides a searchable interface for retrieving water quality data. The system automates the ingestion of CSV data from AWS S3 buckets, processes it through staging and operational tables, and exposes search capabilities through a React frontend backed by a NestJS API.

**Key Technologies:**

- **Frontend:** React/TypeScript with Vite
- **Backend:** NestJS with TypeScript
- **Database:** PostgreSQL with PostGIS extensions
- **Infrastructure:** Docker, Kubernetes/OpenShift, Flyway migrations
- **Automation:** GitHub Actions with scheduled cron workflows
- **Cloud Storage:** AWS S3 (ObjectStore)

---

## Architecture

The system follows a modern microservices-inspired architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (React/TypeScript)              │
│  - Basic Search (Location, Permit, Media, Observation Type) │
│  - Advanced Search (Method, Agency, Classification, etc.)   │
│  - CSV Download Results                                     │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP/REST
┌──────────────────────────▼──────────────────────────────────┐
│          Backend API (NestJS)                               │
│  ┌────────────────┬─────────────┬──────────────────┐        │
│  │  Search Svc    │  Geodata    │  S3 Sync Log     │        │
│  │  (Query)       │  (Location) │  (Metrics)       │        │
│  └────────────────┴─────────────┴──────────────────┘        │
└──────────────────────────┬──────────────────────────────────┘
                           │ TypeORM
┌──────────────────────────▼──────────────────────────────────┐
│      PostgreSQL Database                                    │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ AQI_CSV_IMPORT_OPERATIONAL  (Live Search Data)        │  │
│  │ AQI_CSV_IMPORT_STAGING      (Staging/Import Buffer)   │  │
│  │ Materialized Views          (Dropdown Lists)          │  │
│  │ FileInfo, S3SyncLog, etc.   (Metadata)                │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│        AWS S3 (ObjectStore)                                 │
│  - CSV data files from AQI system                           │
│  - GeoPackage, GIS data, Field Visit data                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Code Structure

### Backend Directory Layout

```
backend/src/
├── app.module.ts                    # Root NestJS module (imports all services)
├── app.controller.ts                # Health checks, root endpoints
├── app.service.ts                   # Core application logic
├── main.ts                          # Application bootstrap
├── ormconfig.ts                     # Database configuration
├── metrics.controller.ts            # Prometheus metrics endpoint
│
├── search/                          # Observation Search Module
│   ├── search.service.ts            # Query builder, CSV streaming, statistics
│   ├── search.controller.ts         # REST endpoints for search/download
│   └── dto/
│       └── basicSearch.dto.ts       # Search filter criteria
│
├── observations/                    # Observations Data Module
│   ├── observations.service.ts      # Observation CRUD operations
│   ├── observations.controller.ts   # Observation endpoints
│   └── entities/
│       └── observation.entity.ts    # Observation data model
│
├── geodata/                         # Geodata Sync Module
│   ├── geodata.service.ts           # Cron job for location sync
│   ├── geodata.controller.ts        # Manual trigger endpoints
│   └── entities/
│       └── file-info.entity.ts      # File metadata tracking
│
├── materialized-views/              # Dropdown Data Views
│   ├── mv_aqi_sampling_agency.entity.ts
│   ├── mv_aqi_project.entity.ts
│   ├── mv_aqi_location_type.entity.ts
│   ├── mv_aqi_medium.entity.ts
│   ├── mv_aqi_observed_property_*.entity.ts  # Multiple views
│   └── ... (18 total materialized views)
│
├── aqi-csv-import-operational/      # CSV Import Status Module
│   ├── aqi-csv-import-operational.service.ts
│   └── entities/
│       └── aqi-csv-import-operational.entity.ts
│
├── s3_sync_log/                     # S3 Sync Logging Module
│   ├── s3_sync_log.service.ts       # Query sync history
│   └── entities/
│       └── s3_sync_log.entity.ts    # Sync attempt tracking
│
├── auth/                            # Authentication Module
│   ├── jwtauth.guard.ts             # JWT token validation
│   └── ... (Keycloak/IDIR integration)
│
├── common/                          # Shared Utilities
├── enum/                            # Enums and Constants
├── middleware/                      # HTTP Middleware (Logging, etc.)
├── util/                            # Helper Functions
└── validation/                      # Data Validation Rules
```

### Frontend Directory Layout

```
frontend/src/
├── main.tsx                         # React entry point
├── App.tsx                          # Root component
├── keycloak.ts                      # IDIR authentication config
├── config.js                        # API endpoints, environment config
│
├── pages/                           # Route pages
│   ├── BasicSearch.tsx              # Basic search interface
│   ├── AdvancedSearch.tsx           # Advanced search interface
│   └── Results.tsx                  # Search results display
│
├── components/                      # Reusable UI components
│   ├── SearchFilters/               # Filter form builders
│   ├── ResultsTable/                # Results display grid
│   └── ... (UI widgets)
│
├── service/                         # API integration
│   ├── api.service.ts               # REST API client
│   ├── auth.service.ts              # Authentication logic
│   └── search.service.ts            # Search API wrapper
│
├── store/                           # State management
└── util/                            # Frontend helpers
```

### Database Schema Key Tables

**Data Tables:**

- `aqi_csv_import_operational` - Live searchable observations
- `aqi_csv_import_staging` - Temporary staging area during imports
- `aqi_csv_import_tmp` - Swap buffer during staging→operational transition

**Metadata Tables:**

- `file_info` - Tracks processed GeoPackage files
- `s3_sync_log` - Records each data synchronization attempt

**Materialized Views (18 total):**

- `mv_aqi_sampling_agency` - Unique agencies collecting samples
- `mv_aqi_project` - Projects and their names
- `mv_aqi_analyzing_agency` - Labs analyzing samples
- `mv_aqi_medium` - Sample media types (water, soil, etc.)
- `mv_aqi_observed_property_*` - Various analytical properties
- `mv_aqi_location_*` - Location and location group hierarchies
- And 6 more for methodology, QC, classification, and work orders

---

## Data Workflow

### Weekly ETL Pipeline

The system runs an automated data ingestion pipeline on a weekly schedule (configurable via cron expressions in environment variables):

```
┌──────────────────────────────────────────────────────────────────┐
│           WEEKLY SCHEDULED WORKFLOW                              │
│                                                                  │
│  1. FETCH & LOAD                (S3 → PostgreSQL Staging)        │
│     └─ Pull CSV files from S3 bucket                             │
│     └─ Stream into AQI_CSV_IMPORT_STAGING table                  │
│     └─ Log start time in S3_SYNC_LOG                             │
│                                                                  │
│  2. REFRESH MATERIALIZED VIEWS  (Generate Dropdown Data)         │
│     └─ Execute REFRESH on all 18 materialized views              │
│     └─ Updates occur in ~seconds (based on staging data)         │
│     └─ Ensures UI dropdowns show latest values                   │
│                                                                  │
│  3. LOG SUCCESS METRICS        (Update S3_SYNC_LOG)              │
│     └─ Record row counts, timestamps, processing duration        │
│     └─ Calculate statistics (unique locations, date ranges, etc.)│
│     └─ Store in S3_SYNC_LOG for monitoring                       │
│                                                                  │
│  4. SWAP TABLES                (Staging → Operational)           │
│     └─ Execute SQL function: run_aqi_table_swap()                │
│     └─ Pre-build all indexes on STAGING table                    │
│     └─ Atomically rename tables:                                 │
│        - OPERATIONAL → TMP (backup)                              │
│        - STAGING → OPERATIONAL (make live)                       │
│        - TMP → STAGING (reset for next week)                     │
│     └─ Search service now queries fresh data                     │
│     └─ Log completion time and swap status                       │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Detailed Step-by-Step Process

#### 1. **Stream CSV from S3 to Staging Table**

**What happens:**

- Cron job in `GeodataService` triggers based on `GEODATA_REFRESH_CRON` schedule
- Connects to AWS S3 bucket (ObjectStore) with credentials from `.env`
- Iterates through CSV files in the configured folder
- For each file:
  - Parses CSV content
  - Transforms to match `AQI_CSV_IMPORT_STAGING` schema
  - Bulk inserts rows via `observationRepository.bulkUpsert()`
  - Tracks import in `S3_SYNC_LOG` table

**Key services involved:**

- `GeodataService.processAndUpload()` - Main cron handler
- `ObservationsService.bulkUpsert()` - Database insertion

**Database state:**

- `AQI_CSV_IMPORT_STAGING` fills with fresh data
- Original `AQI_CSV_IMPORT_OPERATIONAL` unchanged

---

#### 2. **Refresh Materialized Views**

**What happens:**

- After data loads into staging, the system executes REFRESH on all materialized views
- Each view rebuilds from fresh staging data in seconds.  The benefit here is that we don't need to requery the database tables (which would take a long time) to populate the dropdown lists on the UI.  Instead, we just query the materialized views.  Moreover, the results are stored in Redux on the frontend, so the materialized views are only queried once (when users first access the application).
- Examples of what refreshes:
  - `mv_aqi_sampling_agency` → Gets all unique "Sampling_Agency" values
  - `mv_aqi_medium` → Gets all unique media types
  - `mv_aqi_project` → Gets distinct projects and names
  - And 15 more for location types, methods, agencies, etc.

**Database operations:**

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_aqi_sampling_agency;
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_aqi_project;
-- ... (18 views total)
```

**User impact:**

- Frontend dropdowns are immediately populated with latest options and stored in Redux to reduce database queries.
- No old/removed values remain
- Basic Search and Advanced Search filters stay current

**SQL location:** [migrations/sql/V1.0.5\_\_aqi_materialized_vws.sql](../migrations/sql/V1.0.5__aqi_materialized_vws.sql)

---

#### 3. **Log Success Metrics**

**What happens:**

- Throughout the import process, metrics are collected:
  - **Row counts:** How many observations were loaded
  - **Processing duration:** How long the entire cycle took
  - **Status transitions:** IN_PROGRESS → SUCCESS or FAILED
  - **Timestamps:** start_time, finish_time for monitoring
  - **Source folder:** Which S3 folder was processed

**Logged in `S3_SYNC_LOG` table:**

```
id  | process_name              | status    | start_time       | finish_time      | rows_affected
--- | ------------------------- | --------- | ---------------- | ---------------- | --------
1   | public.AQI_AWS_S3_SYNC    | SUCCESS   | 2025-01-15 08:00 | 2025-01-15 08:15 | 45,234
2   | public.AQI_AWS_S3_SYNC    | SUCCESS   | 2025-01-08 08:00 | 2025-01-08 08:14 | 44,891
```

**API endpoint:** `GET /s3-sync-logs` - Retrieves sync history for monitoring

---

#### 4. **Swap Staging to Operational**

**What happens:**

- After verification of staging data quality, the atomic swap occurs
- Ensures zero downtime during transition

**The Swap Process:**

```sql
-- Pre-execution state
OPERATIONAL (indexed, live)     STAGING (new data)     TEMP (empty)
├─ 44.8M rows                   ├─ 45.2M rows
├─ All indexes built            ├─ All indexes built
└─ Being queried                └─ Ready to go live

           ↓ Atomic Swap (milliseconds)

-- Post-execution state
OPERATIONAL (indexed, live)     STAGING (backup)       TEMP (old data)
├─ 45.2M rows                   ├─ 44.8M rows
├─ All indexes built            └─ Previous live data
└─ Search queries run here

```

**SQL function:** `run_aqi_table_swap()` in [migrations/sql/V1.0.8\_\_staging_operational_swap.sql](../migrations/sql/V1.0.8__staging_operational_swap.sql)

**Step-by-step atomicity:**

1. **Verify staging readiness**

   - Check row counts are reasonable
   - Confirm all indexes rebuilt successfully
   - No corruption or errors detected

2. **Rename tables (atomic operation)**

   ```sql
   ALTER TABLE public.AQI_CSV_IMPORT_OPERATIONAL RENAME TO aqi_csv_import_tmp;
   ALTER TABLE public.AQI_CSV_IMPORT_STAGING RENAME TO aqi_csv_import_operational;
   ALTER TABLE public.aqi_csv_import_tmp RENAME TO aqi_csv_import_staging;
   ```

   - This happens in ~1-2 milliseconds
   - All indexes follow the table rename
   - No data is moved, only metadata changed
   - Search queries automatically hit fresh data

3. **Truncate old data from new staging**

   ```sql
   TRUNCATE TABLE public.aqi_csv_import_staging;
   ```

   - Reset staging to empty state
   - Ready for next week's import

4. **Log completion**
   - Record swap status as SUCCESS
   - Set finish_time in S3_SYNC_LOG
   - Alert on any failures

**Why this design:**

- **Atomicity:** Either swap fully succeeds or fully rolls back
- **Zero downtime:** Readers never locked; queries seamlessly transition
- **No data duplication:** Single set of data in one table at a time
- **Fast recovery:** Previous data remains in backup until overwritten

---

### User Experience Flow

1. **User opens Frontend** → React app loads, displays search page
2. **User selects from dropdowns** → Values come from materialized views (updated weekly)
3. **User clicks Search** → Frontend sends query to `/search` endpoint
4. **Backend queries** → SearchService hits `AQI_CSV_IMPORT_OPERATIONAL` table
5. **Results stream to CSV** → Browser downloads file with matching observations
6. **File contains data** → From last week's successful swap + refresh cycle

---

## Environment Configuration

All behavior is parameterized through `.env` file variables locally (and in secrets in OpenShift). This allows different configurations per deployment environment (dev, test, prod).

### Database Configuration

```env
# PostgreSQL Connection
POSTGRES_PASSWORD="enmodswr_password"           # DB password
POSTGRES_USER="enmodswr_user"                  # DB user
POSTGRES_DATABASE="enmodswr"                   # Database name
POSTGRES_HOST="localhost"                      # Host (localhost in dev, service name in k8s)
# POSTGRES_PORT="5432"                         # (optional) Default is 5432

# TypeORM/Prisma
PRISMA_LOGGING=                                # Empty = off, "query" = log SQL
DATABASE_URL=                                  # (optional) Full connection string if needed
```

**When to use:**

- Development: `localhost` with local PostgreSQL
- Docker Compose: Service name (e.g., `postgres`)
- OpenShift/K8s: Service DNS name (e.g., `postgres.default.svc.cluster.local`)

---

### Authentication & Security

```env
# Keycloak / IDIR Integration
KEYCLOCK_CLIENT_ID="enmods-5391"                # Application client ID in Keycloak
JWKS_URI="https://dev.loginproxy.gov.bc.ca/..." # Public key endpoint for JWT validation
JWT_ISSUER="https://dev.loginproxy.gov.bc.ca/..." # Token issuer URL (must match token)

# JWT validation: Backend decrypts/validates tokens using JWKS_URI
# Token issuer must match JWT_ISSUER or validation fails
# Different URLs for each environment (dev.loginproxy vs prod)

users_api_client_id="service-account-team-1886-5422"     # Service account client ID
users_api_client_secret="H0KJJWJggXmxhn2PmotB0Wju1V..."  # Service account secret
users_api_token_url="https://loginproxy.gov.bc.ca/..."   # Where to request tokens
users_api_base_url="https://api.loginproxy.gov.bc.ca/..."  # User API endpoint
css_environment="dev"                          # CSS (Credential Service Set) environment
integration_id=5391                            # Team/app integration identifier
```

**What this does:**

- Backend validates JWT tokens from Keycloak when users log in
- Service-to-service authentication: Backend uses service account to call User API
- Different endpoints per environment (dev, test, prod)

---

### Data Source Configuration

```env
# AQI System API
BASE_URL_BC_API="https://bcenv-enmods-test.aqsamples.ca/api/"  # External AQI API base
OBSERVATIONS_URL="v2/observations"                             # Observations endpoint
OBSERVATIONS_EXPORT_URL="v2/services/export/observations"      # Export endpoint

API_KEY=     # API key for AQI system
AUTH_TOKEN=  # User auth token (test)

```

**What this does:**

- Defines which external AQI system to pull from
- Different API keys per environment
- Used by `GeodataService` to fetch field visit and observation data

---

### Dropdown / Lookup Data Sources

These APIs populate the frontend dropdown menus. They are called during `GeodataService` processing:

```env
# Basic Search Dropdowns
LOCATION_TYPE_CODE_TABLE_API="v1/samplinglocationtypes"
LOCATION_NAME_CODE_TABLE_API="v1/samplinglocations"
PERMIT_NUMBER_CODE_TABLE_API="v1/samplinglocationgroups"
MEDIA_CODE_TABLE_API="v1/mediums"
OBSERVED_PROPERTIES_GROUP_CODE_TABLE_API="v1/analyticalgroups"

# Advanced Search Dropdowns
ANALYTICAL_METHOD_CODE_TABLE_API="v1/analysismethods"
ANALYZING_AGENCY_CODE_TABLE_API="v1/laboratories"
OBSERVED_PROPERTIES_CODE_TABLE_API="v1/observedproperties"
WORKED_ORDER_NO_CODE_TABLE_API="v1/specimens"
SAMPLING_AGENCY_CODE_TABLE_API="v1/fieldvisits"
COLLECTION_METHOD_CODE_TABLE_API="v1/collectionmethods"
QC_SAMPLE_TYPE_CODE_TABLE_API="v1/activities/"
DATA_CLASSIFICATION_CODE_TABLE_API="v2/observations"
SAMPLE_DEPTH_CODE_TABLE_API="v1/activities/"
UNITS_CODE_TABLE_API="v1/units"
SPECIMEN_ID_CODE_TABLE_API="v1/specimens"
PROJECTS_CODE_TABLE_API="v1/projects"
```

**Usage:** These are appended to `BASE_URL_BC_API` to create full URLs. Data from these endpoints is used to build the materialized views that populate the frontend dropdowns.

---

### S3 / Object Storage Configuration

```env
# AWS S3 (ObjectStore) Credentials & Paths
OBJECTSTORE_URL="https://nrs.objectstore.gov.bc.ca"  # S3 endpoint
OBJECTSTORE_ACCESS_KEY="nr-enmods-test"              # S3 access key
OBJECTSTORE_SECRET_KEY= # S3 secret key
OBJECTSTORE_BUCKET="enmods_test"                     # Bucket name (enmods_test, enmods_prod, etc.)
OBJECTSTORE_FOLDER="Data_Catalogue_TEST"             # Folder path within bucket

# Location data endpoints
SAMPLING_LOCATIONS_ENDPOINT="v1/samplinglocations"
SAMPLING_LOCATION_GROUPS_ENDPOINT="v1/samplinglocationgroups"
EXTENDED_ATTRIBUTES_ENDPOINT="v1/extendedattributes"
```

**What this does:**

- Specifies which S3 bucket and folder to read CSV files from
- Different credentials per environment (test vs prod)
- Folder structure: `s3://enmods_test/Data_Catalogue_TEST/` (test) or `s3://enmods_prod/Data_Catalogue_PROD/` (prod)

---

### Scheduling Configuration

```env
# *** These are NOT in the provided .env but would be set in deployment configs ***
# See values.yaml for production and test environments

OBS_REFRESH_CRON="0 2 * * 0"           # Refresh observations every Sunday at 2 AM
GEODATA_REFRESH_CRON="0 1 * * 0"       # Refresh geo/location data every Sunday at 1 AM
```

**Cron Format:** `minute hour day month dayofweek`

**Examples:**

- `0 2 * * 0` = Sunday 2 AM
- `0 8 * * 1` = Monday 8 AM
- `0 */6 * * *` = Every 6 hours
- `0 0 * * *` = Daily midnight
- `@weekly` = Every Sunday midnight

**Where configured:**

- **Dev/Local:** `.env` file
- **Test/Prod:** `charts/app/values.yaml` (Helm values)
- **GitHub Actions:** `.github/workflows/scheduled.yml`

**What happens:**

- Backend uses `@nestjs/schedule` module to register cron jobs
- `GeodataService.processAndUpload()` - Runs on `GEODATA_REFRESH_CRON`
- Orchestrates full ETL: load → refresh views → swap tables → log metrics

---

## Search & Download

### Search Architecture

The search system provides two interfaces:

#### 1. **Basic Search**

Filter by commonly used fields:

- Location Name
- Location Type
- Permit Number
- Media Type (water, soil, etc.)
- Observed Property (analytical property)

#### 2. **Advanced Search**

Additional filtering:

- Analytical Method
- Analyzing Agency (lab)
- Observed Property ID
- Work Order Number
- Sampling Agency
- Collection Method
- QC Sample Type
- Data Classification
- Sample Depth
- Units
- Specimen ID
- Projects
- Date Range

### Query Execution

**Endpoint:** `POST /search`

**Process:**

1. Frontend sends `BasicSearchDto` with selected filters
2. `SearchService.formulateSqlQuery()` builds parameterized WHERE clause
3. Constructs safe SQL:
   ```sql
   SELECT * FROM aqi_csv_import_operational
   WHERE location_id = ANY($1)
     AND locationType = $2
     AND medium = ANY($3)
     AND observed_date_time_start >= $4
     -- ... (and more conditions)
   LIMIT 100,000
   ```
4. Queries execute against `AQI_CSV_IMPORT_OPERATIONAL` table
5. Results stream to CSV file in `/data/` directory
6. Browser downloads CSV

**Return value:** CSV file with matching observations (max 100,000 rows)

### Statistics Collection

While streaming results to CSV, the system collects:

- **recordCount:** Total rows matched
- **uniqueLocations:** How many unique location IDs
- **minObservationDate:** Earliest date in results
- **maxObservationDate:** Latest date in results

These are returned in HTTP response headers for audit/monitoring.

### Performance Optimization

**Indexes on OPERATIONAL table:**

- Rebuilt weekly after swap (in `V1.0.8__staging_operational_swap.sql`)
- Cover frequently searched columns:
  - location_id
  - locationType
  - medium
  - observed_date_time_start/end
  - observed_property_id
  - sampling_agency
  - analyzing_agency
  - project
  - analysis_method
  - collection_method
  - qc_type
  - data_classification
  - depth_upper
  - lab_batch_id
  - specimen_name

**Result:** Queries on 40M+ rows complete in <1 second

---

## Monitoring & Troubleshooting

### Health Check Endpoints

- `GET /health` - Liveness probe (is app running?)
- `GET /health/ready` - Readiness probe (can accept requests?)
- `GET /metrics` - Prometheus metrics (CPU, memory, request latency, database pool status)

### Sync Status

- `GET /s3-sync-logs` - Lists all sync attempts with status/timing

### Logs

- Application logs in stdout (captured by container runtime)
- Query logs (when `PRISMA_LOGGING=query`) show all SQL
- Cron job progress logged with timestamps and error details

---

## Deployment Environments

### Development

- Local PostgreSQL on `localhost:5432`
- `.env` file with all configuration
- Manual cron job triggers (via API endpoint)

### Test

- OpenShift pod with Postgres service
- Helm values in `charts/app/values-test.yaml`
- Scheduled workflows via GitHub Actions
- S3 bucket: `enmods_test`

### Production

- OpenShift pod with Postgres service
- Helm values in `charts/app/values-prod.yaml`
- Scheduled workflows via GitHub Actions (with approval gate)
- S3 bucket: `enmods_prod`
- Database backups enabled
- Rolling deployments (zero downtime)

---

## Summary

The Environmental Monitoring Data - WR system automates the complex process of ingesting environmental observations from external systems, maintaining a curated dataset in PostgreSQL, and exposing it through a user-friendly search interface. Key features:

✅ **Automated Weekly ETL** - Zero manual intervention  
✅ **Atomic Table Swaps** - Zero-downtime updates  
✅ **Materialized Views** - Fast, fresh dropdown data  
✅ **Comprehensive Search** - 12+ filter dimensions  
✅ **CSV Export** - Download results up to 100K rows  
✅ **Audit Logging** - Track all imports and syncs  
✅ **Multi-Environment** - Dev/Test/Prod configuration via `.env`  
✅ **Container Native** - Docker, Kubernetes ready

For questions or to contribute, see [CONTRIBUTING.md](../CONTRIBUTING.md).
