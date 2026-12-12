# Sentinel Zero Call Preparation Console

A single-browser tool for preparing and recording manual sales calls. It contains call scripts, call-note forms, lead selection, callback/DNC marking, and local export/import.

## Verified current limits

- No AI voice provider, phone dialer integration, SMS gateway, CRM API, server database, team sync, or cloud backup is connected in this repository.
- Call activity, lead notes, and do-not-contact status stay in browser local storage without encryption. Do not use it for patient/health information, credentials, or confidential legal/client records.
- It does not itself verify phone ownership, consent, current DNC status, or regulatory compliance. Confirm those before manually dialing.
- The scripts are prompts for human callers. They do not establish that Sentinel Zero services, certifications, or customer outcomes are active.

## December 12, 2026 update

Escaped caller-provided text before rendering the live script to prevent markup injection and clarified the local-only/no-telephony status. JavaScript syntax was checked. This remains a manual call operations prototype, not an AI calling system.
