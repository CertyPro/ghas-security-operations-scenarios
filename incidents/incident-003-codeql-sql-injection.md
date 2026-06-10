# Incident 003 - CodeQL SQL injection finding

**Feature:** Code Scanning (CodeQL)
**Difficulty:** Intermediate
**Time:** 45 to 60 minutes

## The situation

A pull request on `customer-portal` has just been opened. The CodeQL workflow runs as part of CI and posts a code scanning alert directly on the pull request. The change adds a new search endpoint that lets support staff look up customers by name.

The developer who wrote it is confident it is fine because "it is internal staff only". You need to confirm whether CodeQL has found a genuine flaw, and if so, get it fixed before the pull request merges.

## The alert(s) seen

```
Code scanning alert
Rule:     Database query built from user-controlled sources (js/sql-injection)
Severity: High
Tool:     CodeQL
File:     src/handlers/customerSearch.js, line 27
PR:       #318
State:    Open
```

CodeQL shows a data-flow path: an HTTP request parameter flows, untouched, into a string that is concatenated into a SQL query. Sanitised for this training repo, the pattern it flagged looks like this:

```js
// src/handlers/customerSearch.js  (TRAINING EXAMPLE - illustrative, not runnable)
const name = req.query.name;                 // source: user input
const sql  = "SELECT * FROM customers WHERE name = '" + name + "'";  // sink: SQL query
db.query(sql);
```

CodeQL is showing you the **source**, the **sink**, and the **unbroken path** between them. That is the heart of a true SQL injection finding.

## Your task

1. **Triage.** Confirm this is a **true positive**, not noise. Follow CodeQL's data-flow path from source to sink. Decide the priority.
2. **Respond.** Work the code scanning playbook: confirm, fix with a parameterised query, re-run CodeQL, and verify the alert resolves. Decide whether any dismissal is appropriate (it is not, here).
3. **Record.** Capture why this is a real flaw and how the fix removes the data-flow path.

Use `playbooks/code-scanning-response.md` and `triage/exploitability.md`.

## Consider

- [ ] Does the CodeQL path actually run from untrusted input to the query with **no sanitisation in between**? Follow each step it shows you. That is how you confirm a true positive.
- [ ] "Internal staff only" - does that remove the risk? Consider a malicious or compromised insider, and that authorisation can change. Internal is not the same as safe.
- [ ] The fix is to use a **parameterised query** (prepared statement), not to escape or filter the string by hand. Why is parameterisation the correct, durable fix?
- [ ] After you push the fix, what tells you the alert is resolved? (CodeQL re-runs on the new commit and the alert closes when the path is gone.)
- [ ] Would any code scanning **dismissal reason** ever be right here: **False positive**, **Won't fix**, or **Used in tests**? Why is **none** of them appropriate for a confirmed, fixable injection on a live endpoint?
- [ ] Should the org require code scanning to pass before merge (a required status check or a branch protection rule)?

## Deliverable

A completed incident response template plus a triage decision template. Your write-up should:

- Confirm the finding as a **true positive** by walking the source-to-sink path in your own words.
- Reject the "internal only" argument with the insider-threat and changing-authorisation reasoning.
- Describe the fix: replace string concatenation with a parameterised query so user input can never alter the query structure.
- Show how you verified the fix: CodeQL re-ran on the fixed commit and the alert closed automatically.
- Explain why you did **not** dismiss the alert, naming the three dismissal reasons and why each is wrong here.
- Recommend a process control so an injection cannot merge unnoticed next time.
