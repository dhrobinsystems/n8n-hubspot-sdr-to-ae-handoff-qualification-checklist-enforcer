# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer`  
**Copyright Holder:** `2026 dhRobin Systems`

## 1. General Notice

Use at your own risk. The code, workflows, configuration templates, and documentation provided in this repository (`n8n-hubspot-sdr-to-ae-handoff-qualification-checklist-enforcer`) are provided "as is" and "as available" for educational, reference, and architectural demonstration purposes. No warranties—express, implied, or statutory, including warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement—are made regarding any workflow node, script, schema, or integration behavior.

## 2. No Liability

The author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, loss of revenue, lost sales pipeline, corrupted or overwritten CRM records, misrouted leads, missed follow-ups, service interruptions, or reputational harm—resulting from the use, misuse, customization, or deployment of these scripts, templates, and workflows.

## 3. CRM Data, Lead Routing & Alerting Risks

CRM, sales handoff, and messaging automation carries inherent operational risks:

- **Misconfigured Filters & Stage Mappings:** Incorrect `dealstage` IDs, ICP allowlists, or status filters can block valid SQL deals or move deals into unintended pipeline stages.
- **Overwrites & Mutation Side Effects:** Automated `PATCH` requests to CRM deals can overwrite custom fields, stage timestamps, or rejection reasons if custom properties or permissions are not aligned.
- **Lead Routing & Ownership Impact:** Changes to deal stages or handoff statuses can trigger downstream HubSpot workflows, round-robin assignments, commission rules, or SLA timers.
- **Rate Limits & Alerting Storms:** Polling intervals, webhook retries, or misconfigured channels can consume API rate limits or post noisy notifications to Slack channels.

Always leave `SANDBOX_MODE=true` enabled initially, inspect payloads carefully, and test thoroughly in a safe sandbox or staging environment using synthetic test records before connecting to production CRM data or live team channels.

## 4. User Responsibility & Regulatory Compliance

You are solely responsible for:

- Reviewing, testing, hardening, and securing all credentials, webhook endpoints, authentication controls, and network configurations prior to production use.
- Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy regulations (such as GDPR, CCPA/CPRA, and CASL), employment and workplace-monitoring laws or policies that may apply to sales rep activity or rejection logging, API rate-limit policies, and the Terms of Service of **HubSpot**, **Slack**, **n8n**, and any connected third-party platforms.
