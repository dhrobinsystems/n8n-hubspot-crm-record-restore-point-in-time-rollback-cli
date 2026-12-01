# n8n-hubspot-crm-record-restore-point-in-time-rollback-cli

Point-in-time CRM record snapshot and rollback workflow for **n8n** using **HubSpot's Property History API** (`propertiesWithHistory`) across **Contacts**, **Companies**, and **Deals** to an exact ISO-8601 timestamp—complete with safe dry-run diff previews, multi-layer write gates (`SANDBOX_MODE`, `dryRun`, `allowLiveWrite`), header-authenticated webhook triggers, exponential backoff retries, and structured audit reports.

```mermaid
flowchart LR
  A["CLI / Header-Auth Webhook / Manual Trigger"] --> B["Validate & Normalize Config"]
  B --> C["Fetch Property History"]
  C --> D["Resolve Point-in-Time Diff"]
  D --> E{"dryRun is false AND hasChanges is true?"}
  E -- "Yes" --> F["Apply HubSpot Rollback PATCH"]
  E -- "No" --> G["Record Dry-Run / No-Op Preview"]
  F --> H["Merge Outcomes"]
  G --> H["Merge Outcomes"]
  H --> I["Build Rollback Audit Report"]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Accidental CSV imports, bulk workflow mutations, or malformed API integrations often overwrite critical HubSpot CRM fields (`lifecyclestage`, `dealstage`, `hubspot_owner_id`, `annualrevenue`, `phone`, custom properties) across hundreds of records. Manual UI recovery is slow and error-prone. This workflow treats point-in-time recovery as an auditable, deterministic pipeline.

| Concern | Problem in Ad-Hoc CRM Scripts | Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Bulk scripts fail mid-batch on transient network errors or `429` rate limits, leaving half-restored records without clear status. | Per-record processing (`runOnceForEachItem`) with exponential backoff + jitter on HTTP `429` and `5xx`, honoring `Retry-After` headers and stopping immediately on non-retryable `4xx` errors. |
| **Idempotency** | Re-running a rollback script can re-apply stale writes or fail when a property already matches the desired state. | Compares normalized `currentValue` against `targetValue` resolved at or before `targetTimestamp`; emits `no_diff` / `no_changes_needed` when already aligned. |
| **Safety Gates** | Running a mutation script against production CRM records without inspecting diffs risks compounding data loss. | Enforces a 3-layer safety gate: `SANDBOX_MODE=true` (env master switch), `dryRun: true` default, and explicit `allowLiveWrite: true` required before executing `PATCH` requests. |
| **Credential & Payload Hygiene** | Passing API tokens inside item JSON risks leaking secrets into execution logs, audit reports, or webhook responses. | Reads `HUBSPOT_TOKEN` directly from `$env` inside HTTP-calling Code nodes and strips `hsRecord` after diffing so raw CRM payloads and tokens never reach the report. |
| **Schema & Data Integrity** | Blindly copying all HubSpot properties can attempt writes to read-only system properties or erase values when no pre-incident history exists. | Requires explicit `properties` list, blocks system read-only keys and `hs_analytics_*` / `hs_date_entered_*` / `hs_time_in_*` / `hs_v2_*` prefixes, and skips properties lacking history at or before `targetTimestamp`. |
| **Failure Modes** | Missing records (`404`), future timestamps, or oversized batches crash or overload the API. | Validates `objectType`, past-only ISO timestamps, deduplicated IDs, and `ROLLBACK_MAX_RECORDS` upfront, while isolating per-record `404` or `error` states in the merged audit report. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
+------------------------------------------+
| Rollback API / CLI Webhook Trigger       |
| (POST /webhook/hubspot-pit-rollback)     |
| Manual Sandbox Trigger (Pinned Sample)   |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
| Validate & Normalize Config              |
| - Validates objectType & past ISO ts     |
| - Enforces SANDBOX_MODE & max records    |
| - Deduplicates recordIds & properties    |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
| Fetch Property History                   |
| - GET /crm/v3/objects/{type}/{id}        |
| - Requests properties &                  |
|   propertiesWithHistory                  |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
| Resolve Point-in-Time Diff               |
| - Drops raw hsRecord from item output    |
| - Finds latest entry <= targetEpochMs    |
| - Builds changes[] & patchPayload        |
+--------------------+---------------------+
                     |
                     v
          +----------+----------+
          | Live Write & Diff Gate|
          +---+---------------+---+
              |               |
   (dryRun=false & diff)  (dryRun=true or no diff)
              |               |
              v               v
+-------------------------+ +------------------------+
| Apply HubSpot           | | Record Dry-Run /       |
| Rollback PATCH          | | No-Op Preview          |
+------------+------------+ +-----------+------------+
             |                          |
             +------------+-------------+
                          |
                          v
             +--------------------------+
             | Merge Outcomes           |
             +------------+-------------+
                          |
                          v
             +--------------------------+
             | Build Rollback Audit     |
             | Report                   |
             +--------------------------+
```

### Mermaid Flow Diagram

```mermaid
flowchart TD
  T1["Rollback API / CLI Webhook Trigger"] --> V["Validate & Normalize Config"]
  T2["Manual Sandbox Trigger"] --> V["Validate & Normalize Config"]
  V --> F["Fetch Property History"]
  F --> R["Resolve Point-in-Time Diff"]
  R --> G["Live Write & Diff Gate"]
  G -- "Live write with diffs" --> P["Apply HubSpot Rollback PATCH"]
  G -- "Dry-run or no diffs" --> D["Record Dry-Run / No-Op Preview"]
  P --> M["Merge Outcomes"]
  D --> M["Merge Outcomes"]
  M --> A["Build Rollback Audit Report"]
```

### Stage-by-Stage Breakdown

1. **Triggers (`Rollback API / CLI Webhook Trigger`, `Manual Sandbox Trigger`)**
   - Exposes a header-authenticated webhook at `POST /webhook/hubspot-pit-rollback` (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) for CLI scripts (`curl`, Node, Python) and includes a **Manual Sandbox Trigger** with pinned sample JSON (`pinData`) for immediate safe testing inside the n8n editor.
2. **Config & Normalization (`Validate & Normalize Config`)**
   - Validates `objectType` against `contacts`, `companies`, and `deals`.
   - Parses `targetTimestamp` to UTC ISO-8601 and rejects future timestamps (`parsedTs > Date.now()`).
   - Deduplicates `recordIds` and enforces the per-run cap (`ROLLBACK_MAX_RECORDS`, default `500`, max `10000`).
   - Requires an explicit `properties` list so HubSpot returns both current values (`properties=...`) and version arrays (`propertiesWithHistory=...`).
   - Enforces `SANDBOX_MODE` (defaults to `true`, forcing `dryRun = true` regardless of request payload) and requires `SANDBOX_MODE=false`, `dryRun: false`, and `allowLiveWrite: true` for live CRM writes.
   - Verifies `HUBSPOT_TOKEN` is set in `$env` and `HUBSPOT_BASE_URL` uses `https://`, without attaching the token to item JSON.
3. **Data Fetching & Extraction (`Fetch Property History`)**
   - Runs in `runOnceForEachItem` mode and calls `GET {HUBSPOT_BASE_URL}/crm/v3/objects/{objectType}/{recordId}?archived=false&properties=...&propertiesWithHistory=...`.
   - Authenticates via `Authorization: Bearer ${$env.HUBSPOT_TOKEN}`.
   - Handles HTTP `404` as a non-fatal `not_found` item status, retries `429` and `5xx` with exponential backoff + jitter (honoring `Retry-After`), and stops immediately on non-retryable `4xx` responses.
4. **Validation & Diffing (`Resolve Point-in-Time Diff`)**
   - Destructures `{ hsRecord, ...item }` so raw CRM record payloads never propagate to downstream audit reports.
   - Blocks read-only system fields (`hs_object_id`, `createdate`, `lastmodifieddate`, `hs_lastmodifieddate`, `hs_all_accessible_team_ids`, `hs_all_owner_ids`, `hs_all_team_ids`, `hs_merged_object_ids`) and read-only prefixes (`hs_analytics_`, `hs_date_entered_`, `hs_date_exited_`, `hs_time_in_`, `hs_v2_`).
   - Sorts each property's `propertiesWithHistory` entries ascending by timestamp and picks the latest entry with `epochMs <= targetEpochMs`.
   - Records properties lacking history at or before `targetTimestamp` inside `skippedProperties`.
   - Builds `changes` (`property`, `currentValue`, `targetValue`, `resolvedAtTimestamp`, `resolvedSourceType`, `resolvedSourceId`) and `patchPayload` (converting `null` target values to `""` for HubSpot `PATCH` clearing).
5. **Safety Gate & Mutation (`Live Write & Diff Gate`, `Apply HubSpot Rollback PATCH`, `Record Dry-Run / No-Op Preview`)**
   - Routes items where `dryRun === false` and `hasChanges === true` to **Apply HubSpot Rollback PATCH**, which executes `PATCH /crm/v3/objects/{objectType}/{recordId}` with `{ "properties": item.patchPayload }` and exponential backoff on `429`/`5xx`.
   - Routes dry-run, `no_diff`, `not_found`, and `error` items to **Record Dry-Run / No-Op Preview** with zero CRM mutations.
6. **Merge & Reporting (`Merge Outcomes`, `Build Rollback Audit Report`)**
   - Combines both branches in **Merge Outcomes** (`n8n-nodes-base.merge` v3), sorts items back into original `recordIndex` order, computes aggregate metrics (`summary`), and formats a complete Markdown diff/rollback audit report (`markdownReport`).

## Prerequisites & Required Scopes / Credentials

### n8n & HubSpot Requirements

- **n8n Version:** n8n `1.x` supporting Code v2 (`runOnceForEachItem`), Webhook v2, IF v2, and Merge v3 nodes.
- **Environment Variables in n8n:**
  - `HUBSPOT_TOKEN`: HubSpot Private App access token (`YOUR_HUBSPOT_TOKEN`).
  - `SANDBOX_MODE`: Set to `true` initially (enforces dry-run mode across all executions).
- **Webhook Header Auth Credential:** Create a **Header Auth** credential in n8n (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) and attach it to **Rollback API / CLI Webhook Trigger** (for example, Header Name `X-Rollback-Api-Key` and Value `YOUR_WEBHOOK_SECRET_TOKEN`).
- **Required HubSpot CRM Scopes:**
  - `crm.objects.contacts.read` and `crm.objects.contacts.write` (Contacts)
  - `crm.objects.companies.read` and `crm.objects.companies.write` (Companies)
  - `crm.objects.deals.read` and `crm.objects.deals.write` (Deals)

### Pre-Run Checklist

- [ ] Confirm `SANDBOX_MODE=true` is set in your n8n environment during initial validation.
- [ ] Confirm you are targeting synthetic test records (`zzz_TEST_...` / `example.invalid`) or a HubSpot sandbox portal before enabling live writes.
- [ ] Verify the exact past UTC ISO-8601 timestamp (`YYYY-MM-DDTHH:mm:ss.sssZ`) immediately **before** the accidental mass import occurred.
- [ ] Verify every internal property name in `properties` exists on the target HubSpot object and is writable.

## Quick Start & Staged Go-Live Steps

### Step 1: Configure Environment & Import Workflow

1. Copy `.env.example` to `.env` and configure `HUBSPOT_TOKEN=YOUR_HUBSPOT_TOKEN` and `SANDBOX_MODE=true` in your n8n runtime environment.
2. Import `workflow.json` into n8n (`Workflows` -> `Import from File`).
3. Open **Rollback API / CLI Webhook Trigger** and select your **Header Auth** credential (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`).
4. Click **Test workflow** (which uses the pinned sample payload on **Manual Sandbox Trigger**) to verify connectivity and dry-run output.

### Step 2: Stage 1 — Dry-Run Diff Preview via CLI / Webhook (`SANDBOX_MODE=true`)

Activate the workflow and send a dry-run `POST` request to inspect resolved historical values and diffs without writing to HubSpot:

```bash
curl -sS -X POST "https://your-n8n-instance.example/webhook/hubspot-pit-rollback" \
  -H "Content-Type: application/json" \
  -H "X-Rollback-Api-Key: YOUR_WEBHOOK_SECRET_TOKEN" \
  -d '{
    "runId": "pit-dryrun-001",
    "objectType": "contacts",
    "recordIds": ["100000001", "100000002"],
    "properties": ["firstname", "lastname", "lifecyclestage", "hs_lead_status"],
    "targetTimestamp": "2026-11-30T08:00:00.000Z",
    "dryRun": true,
    "allowLiveWrite": false,
    "reason": "Dry-run preview before rolling back accidental CSV import"
  }'
```

### Step 3: Stage 2 — Verify Diffs & Audit Output

Review `summary`, `markdownReport`, and each item's `changes` and `skippedProperties` arrays (see [examples/sample-output.md](examples/sample-output.md)):

- Confirm `targetValue` matches the expected pre-import value and `resolvedAtTimestamp` is at or before `targetTimestamp`.
- Check `skippedProperties` to confirm no critical properties lacked history prior to `targetTimestamp`.

### Step 4: Stage 3 — Controlled Live Rollback (`SANDBOX_MODE=false`)

When ready for live recovery, set `SANDBOX_MODE=false` in your n8n environment, restart/reload environment variables if required by your n8n deployment, and run a small canary batch with both `"dryRun": false` and `"allowLiveWrite": true`:

```bash
curl -sS -X POST "https://your-n8n-instance.example/webhook/hubspot-pit-rollback" \
  -H "Content-Type: application/json" \
  -H "X-Rollback-Api-Key: YOUR_WEBHOOK_SECRET_TOKEN" \
  -d '{
    "runId": "pit-live-canary-001",
    "objectType": "contacts",
    "recordIds": ["100000001"],
    "properties": ["firstname", "lastname", "lifecyclestage", "hs_lead_status"],
    "targetTimestamp": "2026-11-30T08:00:00.000Z",
    "dryRun": false,
    "allowLiveWrite": true,
    "reason": "Restore canary contact after accidental CSV overwrite"
  }'
```

After completing the rollback, set `SANDBOX_MODE=true` again as a standing safeguard.

## Configuration / Environment Variables & Parameters

### Workflow Input Payload Fields

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `objectType` | `string` | No (if env set) | `"contacts"` | Target CRM object type: `"contacts"`, `"companies"`, or `"deals"`. |
| `recordIds` | `string[] \| string` | Yes | `[]` | Array of HubSpot record IDs or a comma-separated string of IDs (deduplicated automatically). |
| `properties` | `string[] \| string` | Yes | `[]` | Explicit list of HubSpot internal property names to fetch history for and roll back. |
| `targetTimestamp` | `string` | Yes (if env set) | `""` | Past ISO-8601 timestamp (`2026-11-30T08:00:00.000Z`). Resolves latest history value `<= targetTimestamp`. |
| `dryRun` | `boolean` | No | `true` | Forced to `true` whenever `SANDBOX_MODE=true`; must be `false` for live writes. |
| `allowLiveWrite` | `boolean` | No | `false` | Explicit second confirmation flag required alongside `dryRun: false` and `SANDBOX_MODE=false`. |
| `maxRetries` | `number` | No | `4` | Maximum retry attempts (`0` to `8`) on HTTP `429` or `5xx` responses. |
| `retryBaseDelayMs` | `number` | No | `1000` | Base delay in milliseconds (`100` to `30000`) for exponential backoff. |
| `runId` | `string` | No | `"pit-<epochMs>"` | Unique identifier for correlating logs and audit reports. |
| `reason` | `string` | No | `"Point-in-time mass-import rollback"` | Operator audit note included in `summary` and item metadata. |

### Environment Variables (`.env`)

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `HUBSPOT_TOKEN` | `string` | *(required)* | HubSpot Private App token read via `$env.HUBSPOT_TOKEN` (never copied into item JSON). |
| `HUBSPOT_BASE_URL` | `string` | `"https://api.hubapi.com"` | HubSpot API base URL (must begin with `https://`). |
| `SANDBOX_MODE` | `string` | `"true"` | Master safety switch (`"true"` or `"false"`). When not `"false"`, forces `dryRun: true`. |
| `HUBSPOT_DEFAULT_OBJECT_TYPE` | `string` | `"contacts"` | Fallback CRM object type when omitted in request payload. |
| `HUBSPOT_DEFAULT_TARGET_TIMESTAMP` | `string` | `""` | Optional fallback past ISO-8601 timestamp. |
| `ROLLBACK_MAX_RECORDS` | `number` | `"500"` | Maximum unique record IDs allowed in a single execution (`1` to `10000`). |
| `HUBSPOT_MAX_RETRIES` | `number` | `"4"` | Default retry count for transient HubSpot `429`/`5xx` responses. |
| `HUBSPOT_RETRY_BASE_DELAY_MS` | `number` | `"1000"` | Default base backoff delay in milliseconds. |
| `N8N_WEBHOOK_URL` | `string` | `"https://your-n8n-instance.example/webhook/hubspot-pit-rollback"` | Target webhook URL used by CLI/automation callers. |
| `AUDIT_SLACK_CHANNEL` | `string` | `"YOUR_SLACK_CHANNEL_NAME"` | Optional Slack channel placeholder for external reporting integrations. |

## Data / Payload / Field / Assertion Reference

### Point-in-Time Resolution & Diff Rules

1. **Dual Query Requirement:** `Fetch Property History` requests both `properties=<csv>` and `propertiesWithHistory=<csv>` so the diff engine can compare the live current value against historical versions.
2. **Timestamp Filtering:** Each entry in `propertiesWithHistory[propName]` is parsed with `Date.parse(entry.timestamp)`, invalid dates are ignored, and valid entries are sorted ascending by epoch milliseconds.
3. **At-or-Before Resolution:** Entries with `entry.epochMs <= targetEpochMs` are filtered; the latest entry (`atOrBefore[atOrBefore.length - 1]`) supplies `targetValue` and `resolvedAtTimestamp`.
4. **Missing Pre-Target History Guard:** If `atOrBefore.length === 0`, the property is added to `skippedProperties` with `reason: "no_history_at_or_before_target_timestamp"` and excluded from `patchPayload`.
5. **Read-Only Property Guard:** Exact keys (`hs_object_id`, `createdate`, `lastmodifieddate`, `hs_lastmodifieddate`, `hs_all_accessible_team_ids`, `hs_all_owner_ids`, `hs_all_team_ids`, `hs_merged_object_ids`) and prefixes (`hs_analytics_`, `hs_date_entered_`, `hs_date_exited_`, `hs_time_in_`, `hs_v2_`) are skipped with `reason: "system_readonly_property"`.
6. **Null Clearing Semantics:** When `targetValue` is `null` (meaning the property was empty prior to `targetTimestamp`), `patchPayload[propName]` is set to `""` so HubSpot's `PATCH` endpoint clears the overwritten value.

### Audit Report Output Schema

```json
{
  "summary": {
    "runId": "pit-dryrun-001",
    "generatedAt": "2026-11-30T10:15:00.000Z",
    "objectType": "contacts",
    "targetTimestamp": "2026-11-30T08:00:00.000Z",
    "sandboxMode": true,
    "dryRun": true,
    "operatorNote": "Dry-run preview before rolling back accidental CSV import",
    "totalRecords": 2,
    "rolledBackCount": 0,
    "dryRunPreviewCount": 1,
    "noChangesCount": 1,
    "notFoundCount": 0,
    "failedCount": 0,
    "totalPropertyChanges": 2
  },
  "markdownReport": "# HubSpot Point-in-Time Rollback Report (pit-dryrun-001)...",
  "records": []
}
```

## Error Handling, Rate Limits & Edge Cases

- **HTTP `429` (Rate Limit) & `5xx` (Server Errors):** Both `Fetch Property History` (`GET`) and `Apply HubSpot Rollback PATCH` (`PATCH`) retry up to `maxRetries` times. If a positive numeric `Retry-After` header is present, backoff waits `Retry-After * 1000` ms; otherwise it waits `retryBaseDelayMs * 2^attempt + random(0..249)` ms.
- **Non-Retryable `4xx` Errors (`400`, `401`, `403`, `422`):** Stops immediately on the first attempt without wasting retries and marks the record `fetchStatus: "error"` or `rollbackStatus: "failed"` with the HTTP status and response details.
- **HTTP `404` (Record Not Found):** Recorded cleanly as `fetchStatus: "not_found"` and `rollbackStatus: "not_found"` without aborting other records in the run.
- **Master Sandbox Guard (`SANDBOX_MODE`):** Even if a caller passes `"dryRun": false` and `"allowLiveWrite": true`, live writes remain blocked unless `SANDBOX_MODE=false` is explicitly configured in the n8n environment.
- **Future Timestamp Rejection:** Any `targetTimestamp` greater than `Date.now()` fails validation immediately.
- **Record Cap Protection:** Requests exceeding `ROLLBACK_MAX_RECORDS` fail upfront before making any HubSpot API calls.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Workflow stays in dry-run even with `"dryRun": false` and `"allowLiveWrite": true` | `SANDBOX_MODE` environment variable is unset or set to `"true"`. | Set `SANDBOX_MODE=false` in n8n's environment variables for the live rollback window, then revert to `SANDBOX_MODE=true`. |
| Validation error: `HUBSPOT_TOKEN environment variable is not set` | `HUBSPOT_TOKEN` is missing from n8n's environment variables or blocked by n8n env access settings. | Add `HUBSPOT_TOKEN` to n8n environment variables and ensure Code nodes can read `$env`. |
| Validation error: `"properties" is required` | Request payload omitted `properties` or passed an empty array/string. | Pass an explicit array of internal property names (e.g., `["lifecyclestage", "hs_lead_status"]`). |
| Validation error: `targetTimestamp must be in the past` | Clock skew or future ISO timestamp supplied. | Provide a valid UTC ISO-8601 timestamp strictly earlier than the current time. |
| `HubSpot PATCH failed with HTTP 400` on a custom or read-only property | HubSpot rejected an invalid enumeration option or an un-listed read-only property. | Inspect `errorMessage` in the audit report, remove the offending property from `properties`, and re-run. |
| `401 Unauthorized` on webhook trigger | Missing or mismatched `Header Auth` header on the CLI `curl` call. | Send the exact header name and secret configured in `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`. |

## Repository Layout

```text
n8n-hubspot-crm-record-restore-point-in-time-rollback-cli/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── workflow.json
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-crm-record-restore-point-in-time-rollback-cli`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
