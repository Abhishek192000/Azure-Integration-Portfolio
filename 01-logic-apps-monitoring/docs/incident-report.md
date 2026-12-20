# Incident Report: la-order-monitor run failed with 404

> Simulated incident in a personal lab. Times are IST, 20 December 2026.

| Field | Details |
| --- | --- |
| Severity | Sev 2 - Warning |
| Affected resource | `la-order-monitor` (Logic App, Consumption) |
| Impact | One workflow run failed and no data was retrieved |
| Detected by | Azure Monitor alert `alert-la-runs-failed` |
| Root cause | The HTTP action pointed to a URL that returns 404 |
| Fix | Restored the correct URL |
| Time to detect | About 4 minutes |
| Time to restore | About 19 minutes |
| Status | Closed |

## Timeline

| Time | Event |
| --- | --- |
| 8:45:57 | Run failed. The HTTP action returned 404 |
| 8:50 | Alert fired and the action group was triggered |
| 9:04:33 | URL corrected. New run succeeded with 200 |
| 9:05 | Alert resolved and the email was received |
| 9:13 | Alert closed |

## Investigation

1. The Recurrence trigger succeeded, so the workflow started normally.
2. The HTTP action failed with 404 Not Found.
3. The server had replied, so DNS and the network path were working.
4. The URL had been changed just before the failure.

## Related finding

The email for the *Fired* alert did not arrive, although the action group was triggered. The *Resolved* email did arrive. The likely cause is that the address had been verified only 6 minutes before the alert. This was not confirmed.

## Prevention

- Test a URL before saving it in the workflow.
- Check the first run after every change.
- Test a new alert only after its email address has been verified.
