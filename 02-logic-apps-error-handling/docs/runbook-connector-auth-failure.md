# Runbook: Connector Authentication Failure (401 or 403)

**Use this when** a managed connector action (Blob Storage, Service Bus, SQL, Outlook) fails with 401 Unauthorized or 403 Forbidden.

## 1. Find the failed action

1. Open **Run history** and select the failed run.
2. Open the scopes until you reach the action with the red mark. Scopes above it are red only because the error bubbles up.
3. Read the status code and the error body.

## 2. Confirm it is an authentication problem

| Code | Meaning | Common causes |
| --- | --- | --- |
| 401 | Not signed in | Missing or expired token or secret |
| 403 AuthenticationFailed | Credentials rejected | Rotated or wrong access key |
| 403 AuthorizationFailure | Signed in, but not allowed | Missing RBAC role, storage firewall or private endpoint |

If the steps before this action succeeded, the problem is between the Logic App and this one service.

## 3. Check what changed

- Was a key, secret or password rotated? Check the target's **Activity log**.
- Was an RBAC role removed, or a firewall rule added?
- When did the last successful run happen?

## 4. Fix the connection

1. Logic App > **API connections** > select the connection.
2. **Edit API connection**.
3. Enter the new key or secret, or **Authorize** again for sign-in based connectors.
4. **Save**. The saved key is never shown again, so an empty key box is normal.

Never paste keys into tickets, chat or screenshots.

## 5. Before you rerun

- **Resubmit** if the workflow itself did not change: it replays the run with its original data.
- Check which steps already completed, to avoid duplicates.

## 6. Verify

1. Confirm that a run succeeded.
2. Confirm the result in the target system, such as the file in the container.

## 7. Escalate

Escalate to the owner of the target service if you have no access to its keys or roles, or if the SLA is at risk.

## 8. Close and prevent

Update the ticket with the cause and fix. Recommend managed identity or Key Vault so the next rotation does not break the connection.
