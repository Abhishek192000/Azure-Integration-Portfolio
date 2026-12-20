# Runbook: Logic App Run Failed

**Use this when** the alert `alert-la-runs-failed` fires or a user reports a failed workflow.

## 1. Acknowledge

Open **Monitoring > Alerts** and set the user response to **Acknowledged**.

## 2. Find the failed step

1. Open **Run history** and select the failed run.
2. Select the step with the red mark.
3. Compare its inputs with its outputs, and read the error body.

Record the start time, status code, error message and client tracking ID.

## 3. Check the scope

- Did one run fail, or all of them?
- When was the last successful run?
- What changed between the two? Check **Versions** and the **Activity log**.

## 4. Act on the status code

| Code | Likely cause | Action |
| --- | --- | --- |
| 400 | Bad data or format | Correct the request |
| 401 | Missing or expired credentials | Renew the secret, key or token |
| 403 | No permission | Check the role or access rule |
| 404 | Wrong URL or missing item | Check the URL and recent changes |
| 408, 429 | Timeout or too many requests | Wait, then retry. Reduce the call rate for 429 |
| 500 | Error inside the target system | Contact its owner if retries fail |
| 503 | Target overloaded or in maintenance | Check its health, then retry |

## 5. Before you rerun

Check whether the failed run already did part of its work. A rerun could create a duplicate order or payment.

## 6. Verify

1. Confirm that a new run has succeeded.
2. Do not rely only on the alert showing **Resolved**.

## 7. Escalate

Escalate if the cause is outside your access, or if the SLA is at risk. Include the details from step 2, the business impact and what you have tried.

## 8. Close

Set the alert to **Closed** and update the ticket with the cause and the fix.
