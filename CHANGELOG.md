# Changelog

All notable changes to `n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- Complete importable n8n workflow (`n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer.json`) with 5-minute HubSpot SQL polling, header-authenticated intake webhook (`hubspot-sdr-handoff-intake`), and interactive Slack Accept/Reject webhook (`slack-ae-handoff-action-YOUR_RANDOM_SUFFIX`).
- Fail-safe `SANDBOX_MODE` (`"true"` by default) gating live HubSpot deal mutations and Slack message dispatches.
- Content-hash idempotency keys (`dealId::<hash>`), skip rules for `PENDING_AE_REVIEW` and `ACCEPTED`, and change-aware re-evaluation for `BLOCKED_INCOMPLETE_HANDOFF`.
- Qualification checklist enforcement for `icp_tier`, `pain_summary` minimum length, and `attendance_confirmed`, plus claim-and-revert protection (`SLACK_POST_FAILED`) when Slack posting fails.
- Repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).
