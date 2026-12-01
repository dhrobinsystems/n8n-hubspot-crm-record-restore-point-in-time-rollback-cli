```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-crm-record-restore-point-in-time-rollback-cli`  
**Publisher:** dhRobin Systems (`https://dhrobinsystems.com`)

## 1. Educational & Architectural Demonstration Purpose

Use at your own risk. The workflows, code snippets, configuration templates, examples, and documentation provided in this repository (`n8n-hubspot-crm-record-restore-point-in-time-rollback-cli`) are provided for educational and architectural demonstration purposes. They are not guaranteed to fit every production environment, HubSpot portal configuration, schema customization, or operational recovery requirement without thorough independent review and testing.

## 2. No Liability

To the maximum extent permitted by applicable law, the author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, data loss, unintended CRM record overwrites, lost revenue or pipeline opportunities, service interruptions, rate-limit lockouts, or reputational harm—arising out of or relating to the use, misuse, modification, or deployment of the scripts, workflows, or documentation in this repository.

## 3. CRM Data, Lead Routing & Alerting Risks

CRM automation and point-in-time rollback workflows carry inherent operational risks:

- **Accidental Overwrites & Partial Rollbacks:** An incorrect `targetTimestamp`, unverified `properties` filter, or misunderstanding of property history timestamps can overwrite valid post-incident edits or leave records partially restored.
- **Misconfigured Filters & Mappings:** Incorrect `objectType` selection, custom property types, or read-only/system fields can produce unintended results.
- **API Rate Limits & Polling/Retry Behavior:** Aggressive request rates, retries, or concurrent executions can consume HubSpot API rate limits or delay other integrations.
- **Downstream Automations, Lead Routing & Alerting:** Restoring historical CRM property values (such as owner, lifecycle stage, or deal stage) can re-trigger HubSpot workflows, change lead routing, alter SLA timers, or send downstream alerts/notifications.
- **Dry-Run & Live Write Controls:** Always run dry-run diff previews (`dryRun: true`) first, inspect every resolved property diff, and test on isolated or synthetic records (`zzz_TEST_...` / `example.invalid`) before enabling live mutations (`dryRun: false` and `allowLiveWrite: true`).

## 4. User Responsibility & Compliance

You are solely responsible for:

- Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to sales rep or owner attribution/reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any connected third-party services.
- Performing thorough validation, backup verification, and testing in a safe staging or sandbox environment before connecting any workflow or script to production environments, live CRM records, or live notification channels.

## 5. License Reference

This repository is licensed under the **MIT License**. See [LICENSE](LICENSE) for full license terms.