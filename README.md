# Supermetrics API — Bruno Collection

A ready-to-run [Bruno](https://www.usebruno.com/) collection for exploring the
Supermetrics APIs — **Management**, **Campaign Management**, **Data Transfer
Service (DTS)**, **Discovery**, and **Data Query**. Every request ships with
sample values and a short description; fill in your credentials and run.

> All values in this collection are **samples/placeholders**. Replace IDs
> (accounts, transfers, workspaces, etc.) with ones from your own team — the
> `List …` requests in each folder are the easiest way to find them.

## Prerequisites

- The [Bruno desktop app](https://www.usebruno.com/downloads), **or** the Bruno
  CLI (`npm install -g @usebruno/cli`) to run requests from the terminal.
- A Supermetrics **API key** and your **Team ID**.

## Setup

1. Copy the example environment file and fill in your values:

   ```bash
   cp .env-example .env
   ```

2. Set the variables in `.env`:

   | Variable                 | Purpose                                                                    |
   |--------------------------|----------------------------------------------------------------------------|
   | `API_KEY`                | Bearer token for most requests, and the `api_key` for Data Query requests. One key can carry every scope, so a single value runs the whole collection |
   | `TEAM_ID`                | Injected into `/teams/{team_id}/…` paths and query params                   |
   | `DS_USER`                | A data source login/username (optional; one Transformations request)       |
   | `BQ_SERVICE_ACCOUNT_KEY` | BigQuery service-account JSON (single-line string) for "Create destination - BQ" |

   `.env` is git-ignored, so your keys are never committed. **Never hard-code
   credentials into `.bru` files.**

3. Open the folder in the Bruno app, or run from the CLI:

   ```bash
   bru run "Query - Data API"     # run one folder
   bru run                        # run everything
   ```

   Bruno loads `.env` from the collection root on its own. **Please note: do not
   pass `--env` or `--env-file`.** Those flags expect a Bruno environment file,
   which this collection does not use. Pointing either at `.env` aborts the run
   and prints the file contents, your API key included, to the terminal.

## Authentication

- Every bearer request inherits one **Bearer token** (`API_KEY`) defined in
  `collection.bru`. A single key can carry every scope, including team and
  workspace management, so the whole collection runs from one value.
- **Data Query** requests use **no bearer**; they pass the key as an `api_key`
  query parameter instead.
- A few endpoints require an **OAuth access token** rather than an API key —
  the legacy `/enterprise/v2` requests at the bottom of **Mgmt - API Keys**, and
  **Discovery / Search data sources for team**. See the "Please note" in those
  requests. For API-key management, use the `/v1/teams/{team_id}/api_keys`
  requests at the top of that folder; they work with a standard API key.

## What's inside

| Folder | What it covers |
|--------|----------------|
| `Auth - Data Source Login Links` | Create/manage single-use OAuth login links |
| `Auth - Data Source Logins` | Inspect connected logins and their accounts |
| `Auth - Team Lists` | Centralised team lists (account-id lists) |
| `Discovery - Data Sources` | Data source catalogue, search, categories, tags |
| `Mgmt - Account Tags` | Account tag CRUD and account membership |
| `Mgmt - API Keys` | API key management for teams and child workspaces |
| `Mgmt - Campaign Management` | Campaign change history (`/campaign/history`, `/campaign/history/accounts`) |
| `Mgmt - Connector Builder` | Custom connector CRUD, secrets, logos, logs, schema |
| `Mgmt - Saved Queries` | List and retrieve saved queries |
| `Mgmt - Team Settings` | Team-level settings |
| `Mgmt - Teams` | Team details, users, roles, licenses, invites |
| `Mgmt - Usage` | Query usage reporting: summary, timeseries, top, errors; raw usage CSV export jobs |
| `Mgmt - Workspaces` | Sub-workspaces, users, invites, license pools |
| `DWH - Destinations` | Warehouse destination config + connection test |
| `DWH - Transfers` | Transfer CRUD, validation, state, options |
| `DWH - Backfills` | Historical backfills |
| `DWH - Transfer Runs` | Transfer run history/status |
| `DWH - Table Groups` | Export/import/edit table-group configs |
| `Query - Custom Fields` | Custom field CRUD + metadata |
| `Query - Data API` | Direct data queries, accounts, fields, batch, history |
| `Query - Data Blending` | Cross-source blend CRUD + querying |
| `Query - Transformations` | Field-level `transform` filters (Liquid syntax) |

## Tips

- **Find IDs fast:** run the `List …` request in a folder, copy an ID from the
  response, and paste it into the path/param of the related `Get`/`Update`
  request.
- **Data Query accounts:** use `Query - Data API / Get accounts` to find account
  IDs your key can access, then use them in the `Get data …` requests.
- Each request has a short description and, where relevant, a **"Please note"**
  with anything worth knowing before you run it.

## API base URLs

| API | Base URL |
|-----|----------|
| Management | `https://api.supermetrics.com/enterprise/v2` and `https://api.supermetrics.com/v1` |
| Data Transfer Service | `https://dts-api.supermetrics.com/v1` |
| Discovery | `https://api.supermetrics.com/datasource` |
| Data Query | `https://api.supermetrics.com/enterprise/v2/query` |
| Campaign Management | `https://api.supermetrics.com/campaign` |

For full endpoint documentation see the
[Supermetrics API docs](https://docs.supermetrics.com/).
