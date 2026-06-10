# Playbook - Secret leak response

**Use for:** incidents 001 and 005, and any secret scanning alert.

The golden rule: **a leaked secret is compromised the moment it leaves your control. Removing it from the code does not make it safe. You must kill the secret itself.** Everything below flows from that.

## Order of operations (do not reorder)

```
1. Contain and revoke   ->   2. Rotate   ->   3. Remove from history   ->   4. Audit   ->   5. Close the alert + prevent recurrence
```

Revocation comes first because it is the only step that actually neutralises the credential. Source-file cleanup and history rewriting are housekeeping; they do not protect anything an attacker may already hold.

## Step 1 - Contain and revoke

1. **Confirm validity.** Secret scanning marks many secrets as **Active** (verified live) or inactive. Treat Active as live. Treat unknown as live.
2. **Identify the credential's issuer** - the cloud provider, the partner API, the database, the internal service.
3. **Revoke or disable the credential at the source.** Delete or deactivate the key in the issuing system so it can no longer authenticate. This is the single most important action in the whole incident.
4. On a **public** repo (incident 005), adopt **assume-breach**: act as though credential-harvesting bots already have it. Do not pause to tidy code first.
5. Do **not** rely on "make the repo private" or "delete the file" as containment. Neither un-exposes a credential.

## Step 2 - Rotate

1. **Issue a new credential** to replace the one you revoked.
2. **Update the consumers** to read the new value from a secrets manager or environment variable, never from committed code.
3. **Coordinate** with the owning team first if rotation will interrupt a running integration (incident 001). Plan the change, have a rollback, then rotate.
4. If **multiple** secrets leaked together (incident 005: a connection string **and** a token), rotate **both**, and sequence the cut-over so there is no window where a revoked credential is still needed.

## Step 3 - Remove from history (secondary, but do it)

1. Removing the secret from the **latest** file is not enough; it still sits in **git history** on every clone.
2. Use a history-rewriting tool (for example `git filter-repo`, or BFG-style cleanup) to purge the value from all commits, then force-update the remote.
3. Understand the trade-off: rewriting history on a shared branch is disruptive and requires coordinating with everyone who has cloned. Because the credential is already **dead** after step 1, history cleanup is about hygiene and avoiding confusion, not about safety.
4. Record that the secret remained recoverable from history until rewritten, which reinforces why revocation (not deletion) was the real fix.

## Step 4 - Audit for misuse

Prove whether the leaked secret was used by anyone unauthorised:

1. **Issuer-side logs** - the cloud provider's or partner's access logs for the revoked key. Look for use from unexpected IPs, regions, or times.
2. **Database logs** (incident 005) - unusual connections, large reads, unexpected queries.
3. **Token usage** - calls made with the token after the leak time.
4. **GitHub audit log** - who pushed it, who had read access, any forks or clones, whether the repo was public and for how long.
5. Establish a **window of exposure** (leak time to revoke time) and assess what could have happened within it.

## Step 5 - Close the alert and prevent recurrence

1. **Close the secret scanning alert with the correct reason.** Once the credential is revoked, the honest reason is **Revoked**. Do not use **False positive** (it was a real secret), **Used in tests** (it was a live production credential), or **Won't fix** (you did fix it).
2. **Enable push protection** so this class of secret is blocked at push time in future. For public repos, make push protection mandatory (incident 005).
3. **Educate the contributor** on reading secrets from environment variables or a secrets manager, and on never committing `.env` files.
4. Add `.env` and similar files to `.gitignore`.

## Closure reason reference (secret scanning)

| Reason         | Use when                                                            |
| -------------- | ------------------------------------------------------------------ |
| **Revoked**    | The secret was real and you have invalidated it. (Our default.)    |
| **False positive** | The match was not actually a secret.                           |
| **Used in tests**  | A non-sensitive value used only for testing, not a live secret. |
| **Won't fix**  | You are accepting the alert without action (rare; justify it).     |
