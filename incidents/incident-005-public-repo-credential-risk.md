# Incident 005 - Credential risk on a public repo

**Feature:** Secret Scanning (public repository)
**Difficulty:** Advanced
**Time:** 45 to 60 minutes

## The situation

CertyPro maintains an **open-source** sample project, `certy-demo-app`, on a **public** repository so the community can learn from it. A contributor merged a pull request that, buried among legitimate changes, committed a `.env` file containing a real database connection string and a real service token. The repository is public, so the moment the commit landed it was visible to the entire internet, and to any bot scraping new public commits.

This is the worst-case timing for a secret: **public exposure of a live credential**. Minutes matter. Automated credential-harvesting bots routinely scan public GitHub for exactly this.

## The alert(s) seen

```
Secret scanning alert #7
Secret type: Database connection string + service token
Location:    .env, lines 3 and 4
Commit:      f9e8d7c on main (PUBLIC repository)
Validity:    Active
State:       Open
```

GitHub also sends partner notifications for some secret types on public repos, and may notify the secret's issuer directly. Sanitised for this training repo, the committed file looked like:

```
# .env  (TRAINING EXAMPLE - all values fake and invalid)
DATABASE_URL="postgres://demo:GHAS_TRAINING_FAKE_PASSWORD_DO_NOT_USE@db.example.invalid:5432/demo"
SERVICE_TOKEN="GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_1234567890"
```

In a real incident these would be live. Treat them as compromised the instant they were public.

## Your task

1. **Triage.** This is the highest-urgency variant of incident 001: a live credential on a **public** repo. Decide your timeline (it should be immediate) and why public exposure removes any "low blast radius" comfort.
2. **Respond.** Work the secret leak playbook under public-exposure pressure: assume compromise, revoke first, rotate, remove from history, and audit hard. Decide the alert closure reason.
3. **Record.** Capture the assume-breach posture, the actions taken, and the misuse audit.

Use `playbooks/secret-leak-response.md`, `triage/business-criticality.md`, and `triage/exploitability.md`.

## Consider

- [ ] On a public repo, the safe assumption is that the secret is **already compromised**, not "might be". How does assume-breach change your steps versus the private-repo case in incident 001?
- [ ] Revoke before anything else. Removing the file or making the repo private later does **not** un-expose a credential that bots may already hold. Why is "make the repo private" not a fix?
- [ ] The database credential could mean **data exposure**, not just access. What does `triage/business-criticality.md` say about the asset behind the credential?
- [ ] Both a connection string **and** a token leaked. Do you rotate both, and in what order, to avoid a window where one still works?
- [ ] What does your misuse audit cover: database access logs, unusual queries, token usage from unexpected locations, the GitHub audit log?
- [ ] Removing the secret from history on a public repo: necessary, but secondary to revocation. Why does the order still hold under public pressure?
- [ ] Going forward: should **push protection** be mandatory on public repos, and should contributors be blocked from committing `.env` files at all?
- [ ] Closure reason: once both credentials are dead, is it **Revoked**? Why not **False positive** or **Used in tests**?

## Deliverable

A completed incident response template plus a triage decision template. Your write-up should:

- State an **immediate** timeline and tie it explicitly to public exposure plus live validity plus the high-value database asset.
- Adopt an **assume-breach** posture from the first line.
- Show the revoke-first ordering for **both** the connection string and the token, and the sequencing that avoids a live-credential gap.
- Explain why making the repo private or deleting the file are **not** substitutes for revocation.
- Detail the misuse audit across database logs, token usage, and the audit log.
- Close the alert as **Revoked**, and recommend mandatory push protection for public repos so a `.env` can never be pushed again.
