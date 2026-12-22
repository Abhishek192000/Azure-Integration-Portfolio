# Incident Report: Create blob failed with 403 after key rotation

> Simulated incident in a personal lab. Times are IST, 22 December 2026.

| Field | Details |
| --- | --- |
| Severity | Sev 2 - Warning |
| Affected resource | `la-order-monitor` (Logic App), API connection `azureblob` |
| Impact | One run failed and its output file was not written to `lab-output` |
| Detected by | Failed run in run history (Catch scope ran, run marked Failed by Terminate) |
| Root cause | The storage access key was rotated, but the API connection still held the old key |
| Fix | Updated the API connection with the new key |
| Time to restore | About 6 minutes |
| Status | Closed |

## Timeline

| Time | Event |
| --- | --- |
| 6:29 PM | Run succeeded and wrote `website-20261222-125943.json` |
| Between 6:29 and 6:35 PM | key1 rotated on storage account `kadli1931` |
| 6:35 PM | Run failed. Create blob (V2) returned 403 Forbidden, AuthenticationFailed |
| Between 6:35 and 6:41 PM | API connection `azureblob` updated with the new key |
| 6:41 PM | New run succeeded and wrote `website-20261222-131103.json` |

## Investigation

1. HTTP 1 succeeded with 200, so the website and the Condition were not the problem.
2. Only **Create blob (V2)** failed. The error body was `"status": 403`, `"message": "AuthenticationFailed"`.
3. 403 AuthenticationFailed from Storage means the request reached the service but the credentials were rejected.
4. The access key had just been rotated. The API connection still held the old key.
5. Try, the Condition and the True branch showed as failed because the error bubbles up from the action that failed.

## Resolution

1. Copied the new key from **Security + networking > Access keys**.
2. Opened **API connections > azureblob > Edit API connection** and saved the new key.
3. Started a new run. It succeeded.
4. Checked `lab-output`: the new file was there, and there was no file for the failed run.

## Prevention

- Use **managed identity** for the connection, so there is no key to rotate.
- If keys are needed, keep them in **Key Vault** and rotate key1 and key2 in turns, updating connections between rotations.
- Announce key rotations to the integration support team.
- Alert on failed runs, so a broken connection is noticed within minutes.
