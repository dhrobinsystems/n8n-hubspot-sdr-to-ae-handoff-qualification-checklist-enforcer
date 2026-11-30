# n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer

An automated n8n workflow that intercepts Sales Development Representative (SDR)-booked Sales Qualified Lead (SQL) deals in HubSpot before Account Executive (AE) acceptance, validates mandatory handoff qualification fields (`icp_tier`, `pain_summary`, and `attendance_confirmed`), blocks incomplete handoffs with SDR remediation notices, and posts an interactive Slack review card with one-click **Accept SQL Handoff** and **Reject Handoff** buttons that update HubSpot stage and log rejection reasons.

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

| Design Dimension | Problem in Naive SDR-to-AE Handoffs | Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Missed webhook events or transient API timeouts leave SQL deals unreviewed or stuck in ambiguous states. | Pairs a 5-minute HubSpot deal search poll with an intake webhook (`hubspot-sdr-handoff-intake`) and automatic HTTP retries (`retryOnFail`, `maxTries: 3`). |
| **Idempotency** | Repeated poll runs or webhook retries post duplicate Slack review cards or re-post identical blocked alerts. | Computes a content hash (`dealId::<hash>`) over normalized `icpTier`, `painSummary`, and `attendanceConfirmed`, skips `PENDING_AE_REVIEW` and `ACCEPTED`, and skips unchanged `BLOCKED_INCOMPLETE_HANDOFF` records. |
| **Safety Gates** | Accidental mutations during setup or testing can overwrite deal stages, alter statuses, or message live Slack channels. | Enforces `SANDBOX_MODE` (failing safe to sandbox unless explicitly `'false'`) across qualified, blocked, and AE action branches. |
| **Observability** | AE rejections happen informally outside CRM records, losing coaching signals and handoff auditability. | Records `ae_handoff_status`, `ae_handoff_reviewed_by`, `ae_handoff_reviewed_at`, and `ae_handoff_rejection_reason` in HubSpot and posts a confirmation message to Slack's `response_url`. |
| **Schema & Data Integrity** | Deals enter AE queues without an approved ICP tier, with shallow pain notes, or without confirmed attendance. | Validates `icp_tier` against `ALLOWED_ICP_TIERS`, `pain_summary` length against `MIN_PAIN_SUMMARY_LENGTH`, and `attendance_confirmed` truthiness before issuing an AE review card. |
| **Failure Modes** | Failed Slack posts can leave a deal stuck as `PENDING_AE_REVIEW` without a card, or invalid webhook IDs can hit HubSpot URLs. | Reverts the HubSpot claim to `SLACK_POST_FAILED` and clears `handoff_idempotency_key` when Slack posting fails, validates numeric `dealId` values, and routes errors to `Log Handoff Error`. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
+-------------------------------------------------------------------------+
| Triggers                                                                |
|  - Schedule Poll (Every 5m)         - Webhook Handoff Intake (HeaderAuth) |
|  - Webhook Slack Accept/Reject Action                                   |
+------------------------------------+------------------------------------+
                                     |
                 +-------------------+-------------------+
                 | (Poll / Intake Flow)                  | (Slack Action Flow)
                 v                                       v
+---------------------------------+     +---------------------------------+
| Load & Normalize Config         |     | Load Config (Slack Action)      |
+----------------+----------------+     +----------------+----------------+
                 |                                       |
                 v                                       v
+---------------------------------+     +---------------------------------+
| Route: Webhook or Poll?         |     | Parse AE Slack Action Payload   |
+--------+---------------+--------+     +----------------+----------------+
  (Webhook)              (Poll)                          |
         |                |                              v
         |                v               +---------------------------------+
         |    +-----------------------+   | Valid AE Action?                |
         |    | Search Pending SQL    |   +--------+---------------+--------+
         |    | Deals in HubSpot      |     (Valid)              (Invalid)
         |    +-----------+-----------+            |                |
         |                |                      v                v
         +--------+-------+          +-----------------------+ +---------------+
                  |                | Live Mode Enabled     | | Ignore        |
                  v                | (AE Action)?          | | Invalid       |
+---------------------------------++---+-------+-------+---+ +---------------+
| Normalize & Deduplicate Handoffs     |  (Live)   (Sandbox)
+----------------+----------------+      |        |
                 |                       v        v
                 v               +-----------+ +-----------+
+---------------------------------+|Update HS  | |Log Sandbox|
| Evaluate Qualification Checklist|Stage/Reas.| |AE Action  |
+----------------+----------------+-----+-----+ +-----------+
                 |                      |
                 v                      v
+---------------------------------++---------------------------------+
| Checklist Passed?               || Build Slack Result Message      |
+--------+---------------+--------+----------------+----------------+
  (True)                   (False)                       |
         |                |                              v
         v                v              +---------------------------------+
+-----------------+ +-------------+    | Post Result to Slack            |
| Build Slack AE  | | Build       |    | (response_url)                  |
| Review Card     | | Blocked     |    +---------------------------------+
+--------+--------+ | Remediation |
         |          +------+------+
         v                 |
+-----------------+        v
| Live Mode       | +-------------+
| (Qualified)?    | | Live Mode   |
+--+-----------+--+ | (Blocked)?  |
(Live)     (Sandbox)+--+--------+--+
   |           |    (Live)  (Sandbox)
   v           v       |        |
+------+   +------+    v        v
|Mark  |   |Log   | +------+ +------+
|HS    |   |Sand. | |Mark  | |Log   |
|Pend. |   |Qual. | |HS    | |Sand. |
+--+---+   +------+ |Block.| |Block.|
   |                +--+---+ +------+
   v                   |
+------+               v
|Post  |            +------+
|Slack |            |Notify|
|Card  |            |SDR   |
+--+---+            +--+---+
   |                   |
   v                   v
+------+            +------+
|Slack |            |Slack |
|Post  |            |Notify|
|OK?   |            |OK?   |
+--+---+            +--+---+
(False)             (False)
   |                   |
   v                   |
+------+               |
|Revert|               |
|Claim |               |
+--+---+               |
   |                   |
   +---------+---------+
             |
             v
+---------------------------------+
| Log Handoff Error               |
+---------------------------------+
```

### Mermaid Flow Diagram

```mermaid
flowchart TD
    A["Schedule Poll Every 5m"] --> D["Load and Normalize Config"]
    B["Webhook Handoff Intake"] --> D
    D --> E["Route Webhook or Poll"]
    E -- "Webhook" --> G["Normalize and Deduplicate Handoffs"]
    E -- "Poll" --> F["Search Pending SQL Deals in HubSpot"]
    F -- "Success" --> G
    F -- "Error" --> W["Log Handoff Error"]
    G --> H["Evaluate Qualification Checklist"]
    H --> I["Checklist Passed"]
    I -- "True" --> J["Build Slack AE Review Card"]
    I -- "False" --> P["Build Blocked Handoff Remediation"]
    J --> K["Live Mode Enabled Qualified"]
    K -- "True" --> L["Mark Deal PENDING_AE_REVIEW in HubSpot"]
    K -- "False" --> O["Log Sandbox Qualified Handoff"]
    L -- "Success" --> M["Post AE Handoff Card to Slack"]
    L -- "Error" --> W
    M -- "Success" --> N["Slack Post OK"]
    M -- "Error" --> V["Revert Claim in HubSpot Slack Failed"]
    N -- "False" --> V
    V --> W
    P --> Q["Live Mode Enabled Blocked"]
    Q -- "True" --> R["Mark Deal Blocked in HubSpot"]
    Q -- "False" --> U["Log Sandbox Blocked Handoff"]
    R -- "Success" --> S["Notify SDR Channel of Blocked Handoff"]
    R -- "Error" --> W
    S -- "Success" --> T["Slack Notify OK"]
    S -- "Error" --> W
    T -- "False" --> W
    C["Webhook Slack Accept Reject Action"] --> X["Load Config Slack Action"]
    X --> Y["Parse AE Slack Action Payload"]
    Y --> Z["Valid AE Action"]
    Z -- "True" --> AB["Live Mode Enabled AE Action"]
    Z -- "False" --> AA["Ignore Invalid Action"]
    AB -- "True" --> AC["Update Deal Stage and Rejection Reason in HubSpot"]
    AB -- "False" --> AD["Log Sandbox AE Action"]
    AC --> AE["Build Slack Result Message"]
    AE --> AF["Post Result to Slack response_url"]
```

### Stage-by-Stage Breakdown

1. **Triggers (`Schedule Poll (Every 5m)`, `Webhook Handoff Intake`, `Webhook Slack Accept/Reject Action`)**:
   - `Schedule Poll (Every 5m)` triggers every 5 minutes to scan HubSpot for candidate SQL deals.
   - `Webhook Handoff Intake` accepts `POST` payloads using `httpHeaderAuth` (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`).
   - `Webhook Slack Accept/Reject Action` receives interactive Slack action `POST` calls on path `slack-ae-handoff-action-YOUR_RANDOM_SUFFIX`.
2. **Config & Source Routing (`Load & Normalize Config`, `Route: Webhook or Poll?`, `Search Pending SQL Deals in HubSpot`)**:
   - Initializes `SANDBOX_MODE="true"`, HubSpot/Slack stage and channel settings, ICP allowlist, and minimum pain summary length.
   - Routes items where `$json.body !== undefined` straight to normalization; otherwise queries HubSpot `/crm/v3/objects/deals/search` for deals in `SQL_HANDOFF_STAGE_ID` that either lack `ae_handoff_status` or are in `BLOCKED_INCOMPLETE_HANDOFF`, `REJECTED`, or `SLACK_POST_FAILED`.
3. **Normalization & Deduplication (`Normalize & Deduplicate Handoffs`)**:
   - Extracts fields from either `data.body` (webhook) or top-level poll items.
   - Computes a content-based `idempotencyKey` (`dealId::<hash>`) from lowercase `icpTier`, `painSummary`, and `attendanceConfirmed`.
   - Skips deals already in `PENDING_AE_REVIEW` or `ACCEPTED`, skips `BLOCKED_INCOMPLETE_HANDOFF` deals whose `handoff_idempotency_key` matches the current key, and deduplicates within the batch.
4. **Qualification Validation (`Evaluate Qualification Checklist`, `Checklist Passed?`)**:
   - Checks `icpTier` presence and membership in `ALLOWED_ICP_TIERS`.
   - Checks `painSummary` presence and length `>= MIN_PAIN_SUMMARY_LENGTH`.
   - Checks `attendanceConfirmed` boolean/truthy state (`true`, `"true"`, `"yes"`, `"confirmed"`).
5. **Qualified Claim, Slack Card & Rollback (`Build Slack AE Review Card`, `Live Mode Enabled (Qualified)?`, `Mark Deal PENDING_AE_REVIEW in HubSpot`, `Post AE Handoff Card to Slack`, `Slack Post OK?`, `Revert Claim in HubSpot (Slack Failed)`, `Log Sandbox Qualified Handoff`)**:
   - Builds a Slack Block Kit card with deal details, pain summary, and **Accept SQL Handoff** / **Reject Handoff** buttons (omitting `targetStage` from the button value so it is resolved from workflow config on click).
   - In live mode (`SANDBOX_MODE` not `'false'`), sets `ae_handoff_status: 'PENDING_AE_REVIEW'` and persists `handoff_idempotency_key` in HubSpot before posting to Slack; if Slack fails or `$json.ok !== true`, reverts HubSpot status to `SLACK_POST_FAILED` and clears `handoff_idempotency_key`.
6. **Blocked Remediation (`Build Blocked Handoff Remediation`, `Live Mode Enabled (Blocked)?`, `Mark Deal Blocked in HubSpot`, `Notify SDR Channel of Blocked Handoff`, `Slack Notify OK?`, `Log Sandbox Blocked Handoff`)**:
   - Formats escaped remediation feedback listing missing/failed checks and required SDR actions.
   - In live mode, updates HubSpot to `BLOCKED_INCOMPLETE_HANDOFF` with `ae_handoff_rejection_reason` and `handoff_idempotency_key`, then notifies `SLACK_SDR_CHANNEL`.
7. **AE Decision Webhook & Response (`Load Config (Slack Action)`, `Parse AE Slack Action Payload`, `Valid AE Action?`, `Ignore Invalid Action`, `Live Mode Enabled (AE Action)?`, `Update Deal Stage & Rejection Reason in HubSpot`, `Log Sandbox AE Action`, `Build Slack Result Message`, `Post Result to Slack (response_url)`)**:
   - Parses Slack's URL-encoded `payload` or direct JSON test bodies, verifies numeric `dealId` (`/^\d+$/`) and `ACCEPT` or `REJECT` action, resolves `AE_ACCEPTED_STAGE_ID` or `AE_REJECTED_STAGE_ID` from config, clears `handoff_idempotency_key` on rejection so re-worked deals can be re-evaluated, patches HubSpot, and posts a status update to `response_url` (setting `replace_original: true` only when HubSpot update succeeds).

## Prerequisites & Required Scopes / Credentials

### HubSpot Requirements
- Predefined credential type `hubspotAppToken` bound to `YOUR_HUBSPOT_CREDENTIAL` (`YOUR_CREDENTIAL_ID`).
- Required scopes: `crm.objects.deals.read` and `crm.objects.deals.write`.
- Required Deal properties: `dealname`, `amount`, `closedate`, `dealstage`, `hubspot_owner_id`, `hs_lastmodifieddate`, `sdr_owner_id`, `ae_owner_id`, `ae_slack_user_id`, `icp_tier`, `pain_summary`, `attendance_confirmed`, `ae_handoff_status`, `ae_handoff_rejection_reason`, `ae_handoff_reviewed_by`, `ae_handoff_reviewed_at`, `handoff_idempotency_key`.

### Slack Requirements
- Predefined credential type `slackApi` bound to `YOUR_SLACK_CREDENTIAL` (`YOUR_CREDENTIAL_ID`) with `chat:write` (and `chat:write.public` if posting to unjoined public channels).
- Interactive Components enabled on the Slack App with Request URL set to your live `Webhook Slack Accept/Reject Action` URL (`https://your-n8n-instance.example/webhook/slack-ae-handoff-action-YOUR_RANDOM_SUFFIX`).

### Webhook & n8n Requirements
- Header Auth credential (`httpHeaderAuth`) bound to `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` (`YOUR_CREDENTIAL_ID`) for `Webhook Handoff Intake`.
- n8n `v1.x` supporting `scheduleTrigger` `1.2`, `webhook` `2`, `set` `3.4`, `if` `2.2`, `code` `2`, `httpRequest` `4.2`, and `noOp` `1`.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Bind Credentials in Sandbox Mode
1. Copy `.env.example` to `.env` and set your environment values; leave `SANDBOX_MODE=true`.
2. Import `n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer.json` into n8n.
3. Replace placeholder credential bindings (`YOUR_CREDENTIAL_ID`) and channel/path placeholders (`YOUR_SLACK_AE_CHANNEL_NAME`, `YOUR_SLACK_SDR_CHANNEL_NAME`, `slack-ae-handoff-action-YOUR_RANDOM_SUFFIX`).

### Step 2: Test Qualified and Blocked Payloads in Sandbox
Send a synthetic qualified payload to `Webhook Handoff Intake` (with `SANDBOX_MODE="true"`):

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-sdr-handoff-intake"   -H "Content-Type: application/json"   -H "YOUR_AUTH_HEADER_NAME: YOUR_AUTH_HEADER_VALUE"   -d '{
    "dealId": "900001001",
    "aeSlackUserId": "U00000000AE",
    "properties": {
      "dealname": "zzz_TEST_Northwind_SQL",
      "amount": "60000",
      "dealstage": "qualifiedtobuy",
      "sdr_owner_id": "10001",
      "ae_owner_id": "20002",
      "icp_tier": "Tier 1",
      "pain_summary": "Manual CRM handoffs and missed follow-ups slow enterprise qualification cycles.",
      "attendance_confirmed": "true"
    }
  }'
```

Confirm the execution reaches `Log Sandbox Qualified Handoff`, and test a second synthetic record (`zzz_TEST_Missing_Fields`) to verify `Log Sandbox Blocked Handoff`.

### Step 3: Test Slack Action Parsing and Go Live
1. Send a synthetic Slack action payload (`dealId: "900001001"`, `action: "REJECT"`) to the Slack action webhook in sandbox mode and verify `Log Sandbox AE Action`.
2. Verify pipeline stage IDs (`qualifiedtobuy`, `presentationscheduled`, `appointmentscheduled`) in HubSpot.
3. Set `SANDBOX_MODE` to `"false"`, activate the workflow, test end-to-end on synthetic `zzz_TEST_` deals first, and monitor `Log Handoff Error` for any API issues.

## Configuration / Environment Variables & Parameters

| Parameter / Variable | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `SANDBOX_MODE` | `string` (boolean-like) | `"true"` | Any value other than `'false'` (case-insensitive) keeps the workflow in sandbox mode without HubSpot writes or Slack posts. |
| `HUBSPOT_BASE_URL` | `string` | `"https://api.hubapi.com"` | Base URL for HubSpot CRM v3 deal search and update endpoints. |
| `SLACK_HANDOFF_CHANNEL` | `string` | `"YOUR_SLACK_AE_CHANNEL_NAME"` | Slack channel receiving qualified SQL review cards with Accept/Reject buttons. |
| `SLACK_SDR_CHANNEL` | `string` | `"YOUR_SLACK_SDR_CHANNEL_NAME"` | Slack channel receiving blocked handoff remediation notices (falls back to `SLACK_HANDOFF_CHANNEL`). |
| `SQL_HANDOFF_STAGE_ID` | `string` | `"qualifiedtobuy"` | HubSpot `dealstage` internal ID queried during scheduled polling. |
| `AE_ACCEPTED_STAGE_ID` | `string` | `"presentationscheduled"` | HubSpot `dealstage` internal ID applied when an AE accepts a handoff. |
| `AE_REJECTED_STAGE_ID` | `string` | `"appointmentscheduled"` | HubSpot `dealstage` internal ID applied when an AE rejects a handoff. |
| `ALLOWED_ICP_TIERS` | `string` | `"Tier 1,Tier 2,ICP-A,ICP-B"` | Comma-separated case-insensitive allowlist of valid `icp_tier` values. |
| `MIN_PAIN_SUMMARY_LENGTH` | `number` | `25` | Minimum character length required for `pain_summary`. |

## Data / Payload / Field / Assertion Reference

### Key HubSpot Properties & State Transitions

| Property | Values / Format | Purpose |
| --- | --- | --- |
| `ae_handoff_status` | `PENDING_AE_REVIEW`, `SLACK_POST_FAILED`, `BLOCKED_INCOMPLETE_HANDOFF`, `ACCEPTED`, `REJECTED` | Tracks handoff enforcement and AE review lifecycle state. |
| `handoff_idempotency_key` | `<dealId>::<hash36>` | Content hash of `icpTier`, `painSummary`, and `attendanceConfirmed`; cleared on `SLACK_POST_FAILED` and `REJECTED`. |
| `ae_handoff_rejection_reason` | `string` | Stores checklist failure summary when blocked or AE rejection reason when rejected; cleared on `ACCEPTED`. |
| `ae_handoff_reviewed_by` | `string` | Acting Slack user name/ID/username recorded on AE Accept or Reject. |
| `ae_handoff_reviewed_at` | `ISO-8601` timestamp | UTC timestamp recorded when AE Accept or Reject is processed. |
| `dealstage` | Stage internal ID | Updated to `AE_ACCEPTED_STAGE_ID` or `AE_REJECTED_STAGE_ID` upon valid AE decision. |

### Checklist Assertions
- **ICP Tier**: Must be non-empty and match `ALLOWED_ICP_TIERS` (`MISSING_ICP_TIER` or `INVALID_ICP_TIER (<val>)`).
- **Pain Summary**: Must be non-empty and `length >= MIN_PAIN_SUMMARY_LENGTH` (`MISSING_PAIN_SUMMARY` or `PAIN_SUMMARY_TOO_SHORT (<len>/<min> chars)`).
- **Attendance Confirmed**: Must be boolean `true` or `'true'`, `'yes'`, `'confirmed'` (`ATTENDANCE_NOT_CONFIRMED`).

## Error Handling, Rate Limits & Edge Cases

- **Transient HTTP Errors & Retries**: HubSpot and Slack `httpRequest` nodes use `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 1000ms`–`1500ms`, and `onError: continueErrorOutput` routed to `Log Handoff Error`.
- **Claim Rollback on Slack Failure**: If `Post AE Handoff Card to Slack` errors or returns `$json.ok !== true`, `Revert Claim in HubSpot (Slack Failed)` sets `ae_handoff_status` to `'SLACK_POST_FAILED'` and clears `handoff_idempotency_key` so subsequent runs can retry cleanly.
- **Input Validation & Malformed Payloads**: `Parse AE Slack Action Payload` wraps JSON parsing in `try/catch`, checks `/^\d+$/` on `dealId` and `ACCEPT`/`REJECT` on `action`, routes invalid payloads to `Ignore Invalid Action`, and resolves `targetStage` from workflow config rather than request input.
- **Polling Cap & Deduplication**: HubSpot search queries cap results at `limit: 50` sorted by `hs_lastmodifieddate` descending and deduplicate items per `dealId|idempotencyKey`.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Workflow stays in sandbox mode when `SANDBOX_MODE` is set | `SANDBOX_MODE` is not `'false'` or typo in value | Set `SANDBOX_MODE` explicitly to `false` for live execution. |
| Qualified deal moves to `SLACK_POST_FAILED` | Slack token lacks `chat:write`, bot is not in `SLACK_HANDOFF_CHANNEL`, or channel name is invalid | Invite the Slack bot to the channel, verify scopes, and check `Log Handoff Error` output. |
| Slack button click does nothing or hits `Ignore Invalid Action` | Non-numeric `dealId` or unexpected `action` value in button payload | Ensure `dealId` is numeric (`/^\d+$/`) and `action` is `'ACCEPT'` or `'REJECT'`. |
| HubSpot search returns no deals | Deals are not in `SQL_HANDOFF_STAGE_ID` or already have `ae_handoff_status` set to `PENDING_AE_REVIEW` or `ACCEPTED` | Verify internal stage ID (`qualifiedtobuy`) and check `ae_handoff_status` on target deals. |
| Webhook intake returns 401/auth error | Missing or mismatched header auth credential on `Webhook Handoff Intake` | Configure `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` and pass the expected header in requests. |

## Repository Layout

```text
n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer/
├── n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer.json  # Complete importable n8n workflow
├── README.md                                                          # Engineering documentation and guide
├── DISCLAIMER.md                                                      # Liability limitation and CRM risk notice
├── LICENSE                                                            # MIT License (2026 dhRobin Systems)
├── CHANGELOG.md                                                       # Release history starting at v1.0.0
├── .env.example                                                       # Environment template with safe placeholders
├── .gitignore                                                         # Git ignore rules for secrets and artifacts
└── examples/
    └── sample-output.md                                               # Sanitized sandbox and live sample outputs
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
