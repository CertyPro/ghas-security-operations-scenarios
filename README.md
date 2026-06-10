# GHAS Security Operations Scenarios

Part of [Certy](https://certy.pro) - training for the **GitHub Advanced Security (GH-500)** certification.

This repository teaches what to do **after an alert appears**. It maps to the newer **Domain 5: Security Operations** area of GH-500: best practices, prioritisation, and remediation. Where the other labs in the [CertyPro](https://github.com/CertyPro) family teach you to enable and configure GitHub Advanced Security (GHAS) features, this repository is scenario and incident based: you are handed a realistic situation, you triage it, and you write your response.

> **This is defensive security education.** Every secret, token, and credential in this repository is obviously fake and invalid (for example `GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_1234567890`). There are no working exploits, payloads, or malware here. We describe how to **remediate**, never how to attack.

## Who this is for

- Learners preparing for GH-500 who can already turn GHAS features on, but want to practise the operational judgement the exam now tests.
- Security engineers, developers, and security managers who own the inbox of alerts that GHAS produces.
- Anyone who has ever asked "I have 400 open alerts - which one do I touch first?"

## How to use this repository

1. **Pick an incident** from `incidents/`. Read the situation and the alerts as if they had just landed in your queue.
2. **Triage it** using the explainers in `triage/`. Decide severity versus priority, judge exploitability, reachability, and business criticality.
3. **Work the playbook** in `playbooks/` that matches the alert type. Follow the defensive, step-by-step response.
4. **Write your response** using the templates in `answer-templates/`. Fill in the incident response template and the triage decision template.
5. **Compare and reflect.** Each incident ends with a Deliverable and a Consider checklist so you can self-mark.

You learn by doing the work an analyst actually does, then writing it up the way an analyst actually writes it up.

## The incidents

| ID  | Title                                | Primary GHAS feature        | Core skill practised                          |
| --- | ------------------------------------ | --------------------------- | --------------------------------------------- |
| 001 | Leaked secret in a commit            | Secret Scanning             | Revoke, rotate, remove from history, audit    |
| 002 | Critical dependency vulnerability    | Dependabot                  | Reachability and exploitability judgement     |
| 003 | CodeQL SQL injection finding         | Code Scanning (CodeQL)      | Confirming a true positive and fixing safely  |
| 004 | Low-severity alert overload          | Dependabot and Code Scanning| Prioritisation and noise reduction            |
| 005 | Credential risk on a public repo     | Secret Scanning (public)    | Time-critical public exposure response        |

## Mapping to Security Operations and remediation

| Operational task                       | Where it lives in this repo                                             |
| -------------------------------------- | ---------------------------------------------------------------------- |
| Telling severity from priority         | `triage/severity-vs-priority.md`                                       |
| Judging whether a flaw is exploitable  | `triage/exploitability.md`                                            |
| Judging whether vulnerable code runs   | `triage/reachability.md`                                              |
| Weighing the asset that is at risk     | `triage/business-criticality.md`                                     |
| Responding to a leaked secret          | `playbooks/secret-leak-response.md`                                   |
| Responding to a vulnerable dependency  | `playbooks/dependency-vulnerability-response.md`                      |
| Responding to a code scanning finding  | `playbooks/code-scanning-response.md`                                 |
| Reviewing and recording a false positive | `playbooks/false-positive-review.md`                                |
| Writing up the response                | `answer-templates/`                                                   |

## Alert handling, accurate to GitHub

This material uses the real closure and dismissal vocabulary GitHub gives you, so your practice matches the product:

- **Secret scanning alerts** are closed with a reason: **Revoked**, **False positive**, **Used in tests**, or **Won't fix**.
- **Dependabot alerts** are dismissed with a reason: **A fix has already been started**, **No bandwidth to fix this**, **Risk is tolerable to this project**, **This alert is inaccurate**, or **Vulnerable code is not actually used**.
- **Code scanning alerts** are dismissed with a reason: **False positive**, **Won't fix**, or **Used in tests**.

Knowing which reason to pick, and being able to justify it, is exactly the judgement Domain 5 assesses.

## Sibling repositories

These work alongside the wider CertyPro GHAS learning path:

- [certy-ghas-course-content](https://github.com/CertyPro/certy-ghas-course-content) - the lessons that back these scenarios.
- [ghas-vulnerable-app-lab](https://github.com/CertyPro/ghas-vulnerable-app-lab) - a deliberately weak app to scan.
- [ghas-secret-protection-lab](https://github.com/CertyPro/ghas-secret-protection-lab) - secret scanning and push protection practice.
- [ghas-codeql-lab](https://github.com/CertyPro/ghas-codeql-lab) - CodeQL query and analysis practice.
- [ghas-supply-chain-security-lab](https://github.com/CertyPro/ghas-supply-chain-security-lab) - Dependabot and the dependency graph.
- [ghas-security-admin-sim](https://github.com/CertyPro/ghas-security-admin-sim) - org and enterprise security administration.
- [ghas-remediation-playbook](https://github.com/CertyPro/ghas-remediation-playbook) - the remediation reference these scenarios draw on.

## Licence

See the `LICENSE` file in this repository.

---

Built by [Certy](https://certy.pro) - [github.com/CertyPro](https://github.com/CertyPro).
