# Incident 001 - Leaked secret in a commit

**Feature:** Secret Scanning
**Difficulty:** Foundational
**Time:** 30 to 45 minutes

## The situation

You are the on-call security engineer for **CertyPro**. At 09:14 a developer pushed three commits to the `main` branch of an internal service repository, `payments-gateway`. The repository is **private** and belongs to the org. Secret scanning is enabled across the org, and Dependabot and code scanning are also on.

The developer was wiring up a new outbound integration and, in a hurry, pasted a working API token directly into a configuration file instead of reading it from an environment variable. They have since gone into a long planning meeting and are not answering Slack.

## The alert(s) seen

You receive a secret scanning alert in the **Security** tab of the repository:

```
Secret scanning alert #42
Secret type: Cloud provider API key (partner pattern)
Location:    config/integration.yaml, line 12
Commit:      a1b2c3d on main
Validity:    Active (token verified as live by the partner)
State:       Open
```

The offending line, sanitised for this training repo, looks like this:

```yaml
# config/integration.yaml  (TRAINING EXAMPLE - this value is fake)
partner_api_key: "GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_1234567890"
```

In a real incident the value would be a genuine, live credential, which is why the alert reports **Validity: Active**. Treat it as live.

## Your task

1. **Triage.** Decide how urgent this is and why. Is a private repository a lower priority than a public one? Does the **Active** validity status change your timeline?
2. **Respond.** Work the leaked secret playbook end to end: contain, revoke, rotate, remove from history where appropriate, and audit for misuse. Decide the correct **closure reason** for the secret scanning alert.
3. **Record.** Capture who you contacted, what you revoked, what you rotated, and what evidence you checked.

Use `playbooks/secret-leak-response.md` for the steps and `triage/` for the judgement.

## Consider

- [ ] What is the **first** action - revoke the credential, or remove it from the file? (Order matters. Removing it from code does not make a leaked secret safe.)
- [ ] The token is verified **Active**. How does that move it up your priority list?
- [ ] The repo is private. Does that mean nobody outside the org could have seen it? Who has read access, and were there forks, clones, or CI logs?
- [ ] Rotating the key will break the running integration. Who needs to know before you rotate, and what is the rollback?
- [ ] The secret is in git **history**, not just the latest file. Does deleting the line fix that?
- [ ] What is the correct alert closure reason once the key is dead: **Revoked**, **False positive**, **Used in tests**, or **Won't fix**? Why?
- [ ] Should you turn on **push protection** so this class of mistake is blocked at push time in future?
- [ ] What evidence proves the leaked key was, or was not, used by anyone unauthorised?

## Deliverable

A completed `answer-templates/incident-response-template.md` for this incident, plus a `answer-templates/triage-decision-template.md`. Your write-up should:

- State the priority you assigned and the single fact that most drove it (the live validity).
- Show the revoke-first ordering: contain and revoke the credential **before** worrying about the source file.
- List the rotation steps and who you coordinated with so the integration kept working.
- Explain your decision on history rewriting and the trade-offs (rewriting history on a shared branch is disruptive; the real fix is that the key is now dead).
- Name the audit you performed to check for misuse (partner-side access logs, CI logs, repository audit log).
- Close the alert as **Revoked** and justify that choice over the other reasons.
