# Answer templates

These templates are how you turn a worked incident into a written response, the way a real security analyst documents one. After you triage an incident from `incidents/` and follow the matching playbook from `playbooks/`, fill in these templates as your Deliverable.

## The two templates

- **`incident-response-template.md`** - the full write-up of one incident: what happened, what you did, in what order, and how you verified it. One per incident.
- **`triage-decision-template.md`** - a focused record of a single prioritisation decision: severity versus priority, and the exploitability, reachability, and business-criticality reasoning behind it. Use one per alert you are ranking. In incident 004 you will fill in several.

## How to use them

1. **Copy, do not edit in place.** Make a copy per incident, for example `my-answers/incident-001-response.md`, so the blank templates stay reusable.
2. **Work the incident first.** Triage with `triage/`, respond with `playbooks/`. Only then write it up.
3. **Be specific.** "Rotated the key" is weak. "Revoked the partner key in the partner console at 09:31, issued a replacement, updated the secret in the secrets manager, redeployed" is a real answer.
4. **Name your reasons.** Whenever you close or dismiss an alert, state the exact GitHub reason and why it is right over the alternatives.
5. **Self-mark.** Compare your write-up against the **Deliverable** and **Consider** sections of the incident.

## What good looks like

A strong answer demonstrates the Domain 5 skills the exam tests:

- **Priority is derived, not copied.** You show how severity plus exploitability plus reachability plus business value produced your priority.
- **Order of operations is correct.** Secrets: revoke first. Dependencies: confirm and judge before patching. Code: confirm true positive before fixing.
- **Closure and dismissal reasons are accurate and justified**, using GitHub's real vocabulary.
- **Verification is explicit.** You say how you know the alert is actually resolved.
- **Prevention is included.** You note the control that stops a repeat.

British English throughout, and no em dashes - use a spaced hyphen.
