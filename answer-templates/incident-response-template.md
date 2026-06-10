# Incident response - <incident id and title>

> Copy this file per incident (for example `my-answers/incident-001-response.md`). Fill every section. British English, no em dashes.

## 1. Summary

- **Incident:** <id and one-line description>
- **Repository:** <repo name> (public / private)
- **GHAS feature:** <secret scanning / Dependabot / code scanning>
- **Date and time detected:** <when the alert appeared>
- **Responder:** <your name / role>
- **Final state:** <resolved / mitigated / accepted>

## 2. The alert(s)

- **Alert type and id:** <e.g. secret scanning alert #42>
- **Severity / validity:** <Critical, High, Active, etc.>
- **Location:** <file, line, commit, package, version>
- **What the tool claimed:** <secret pattern matched / vulnerable version present / data-flow source to sink>

## 3. Triage and priority

Summarise here, and attach a completed `triage-decision-template.md` for the key decision.

- **Severity (intrinsic):** <label / CVSS>
- **Exploitability:** <public exploit? attacker-controlled input? preconditions?>
- **Reachability:** <does the vulnerable code run? is the path attacker-reachable?>
- **Business criticality:** <what asset is at risk and its value>
- **Priority assigned:** <Immediate / High / Medium / Low>
- **The single fact that drove the priority:** <e.g. live validity on a public repo>

## 4. Response actions (in order)

List exactly what you did, in sequence. For secrets, revoke must come first.

| # | Action | Detail | Time |
| - | ------ | ------ | ---- |
| 1 | <e.g. Revoke credential> | <where, how> | <time> |
| 2 | <e.g. Rotate> | <new credential, consumers updated> | <time> |
| 3 | <e.g. Remove from history> | <tool used, branches affected> | <time> |
| 4 | <e.g. Audit> | <logs checked, window of exposure> | <time> |
| 5 | <e.g. Prevent recurrence> | <push protection, required check> | <time> |

## 5. Coordination and communication

- **Who you contacted and why:** <owning team, on-call, partner>
- **Impact of your fix on others:** <integration downtime, breaking change>
- **Rollback plan:** <if the fix went wrong>

## 6. Audit for misuse

- **Logs reviewed:** <issuer logs, database logs, token usage, GitHub audit log>
- **Window of exposure:** <leak time to revoke/fix time>
- **Findings:** <evidence of misuse, or none found>

## 7. Verification

- **How you confirmed the fix worked:** <CodeQL re-ran and alert closed / fixed version in lockfile / credential no longer authenticates>
- **Alert final state and reason:**
  - **Closed automatically by fix** <yes/no>, or
  - **Closed / dismissed with reason:** <Revoked / False positive / Used in tests / Won't fix / Dependabot reason>
  - **Why this reason over the alternatives:** <justification>

## 8. Prevention

- **Control(s) added:** <push protection, required status check, branch protection, .gitignore, scheduled updates>
- **Lesson / follow-up:** <training, batching the fix across repos>

## 9. Reflection (self-mark)

- Did your order of operations match the playbook? <yes/no, note any gap>
- Did your priority match the incident's Deliverable? <yes/no>
- Was your closure / dismissal reason the one the incident expected? <yes/no>
