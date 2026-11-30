# Sample Outputs & Execution Traces

All examples below use synthetic test records (`zzz_TEST_`) and placeholder identifiers for `n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer`.

## 1. Sandbox Qualified Handoff (`SANDBOX_MODE=true`)

Input deal: `zzz_TEST_Northwind_SQL` (`dealId: "900001001"`, `icp_tier: "Tier 1"`, `pain_summary` length `78`, `attendance_confirmed: "true"`).

```json
{
  "mode": "SANDBOX",
  "outcome": "WOULD_MARK_PENDING_AE_REVIEW_AND_POST_SLACK_CARD",
  "dealId": "900001001",
  "dealName": "zzz_TEST_Northwind_SQL",
  "slackChannel": "YOUR_SLACK_AE_CHANNEL_NAME",
  "idempotencyKey": "900001001::1x9k2p4",
  "timestamp": "2026-11-30T22:05:00.000Z"
}
```

## 2. Blocked Incomplete Handoff (`SANDBOX_MODE=false`)

Input deal: `zzz_TEST_Missing_Fields` (`dealId: "900001002"`, `icp_tier: ""`, `pain_summary: "Short note"`, `attendance_confirmed: false`).

### HubSpot `PATCH` Payload (`/crm/v3/objects/deals/900001002`)
```json
{
  "properties": {
    "ae_handoff_status": "BLOCKED_INCOMPLETE_HANDOFF",
    "ae_handoff_rejection_reason": "MISSING_ICP_TIER; PAIN_SUMMARY_TOO_SHORT (10/25 chars); ATTENDANCE_NOT_CONFIRMED",
    "handoff_idempotency_key": "900001002::2m4n8q1"
  }
}
```

### SDR Channel Remediation Message (`YOUR_SLACK_SDR_CHANNEL_NAME`)
```text
Handoff blocked for deal *zzz_TEST_Missing_Fields* (`900001002`).
*Missing / Failed Checks:* MISSING_ICP_TIER; PAIN_SUMMARY_TOO_SHORT (10/25 chars); ATTENDANCE_NOT_CONFIRMED
*Required Actions Before AE Handoff:*
- Set valid `icp_tier` (Tier 1,Tier 2,ICP-A,ICP-B)
- Provide `pain_summary` with at least 25 characters
- Confirm prospect attendance (`attendance_confirmed = true`)
```

## 3. AE Reject Action via Slack Webhook (`SANDBOX_MODE=false`)

### HubSpot `PATCH` Payload (`/crm/v3/objects/deals/900001001`)
```json
{
  "properties": {
    "dealstage": "appointmentscheduled",
    "ae_handoff_status": "REJECTED",
    "ae_handoff_reviewed_by": "ae.reviewer.sample",
    "ae_handoff_reviewed_at": "2026-11-30T22:10:00.000Z",
    "ae_handoff_rejection_reason": "Incomplete qualification or misaligned SQL handoff (AE rejected via Slack)",
    "handoff_idempotency_key": ""
  }
}
```

### Slack Follow-Up Payload Sent to `response_url`
```json
{
  "replace_original": true,
  "text": ":x: SQL handoff *REJECTED* by <@U00000000AE> for deal `900001001` (stage -> `appointmentscheduled`). Reason: _Incomplete qualification or misaligned SQL handoff (AE rejected via Slack)_"
}
```
