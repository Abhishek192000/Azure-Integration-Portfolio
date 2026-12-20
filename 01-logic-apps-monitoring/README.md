# Project 1: Logic Apps Monitoring and Troubleshooting

[Back to portfolio](../README.md)

A hands-on lab that follows one incident from start to finish: build a workflow, break it on purpose, detect the failure with Azure Monitor, find the cause, fix it and prove the fix.

> This is a personal learning lab, not a production system. The failures were simulated. The images are photos of my Azure portal, straightened and brightened so they are easier to read.

## Architecture

```mermaid
flowchart LR
    T[Recurrence trigger<br/>every hour] --> H[HTTP action<br/>GET]
    H --> W[Test website<br/>httpbin.org]
    H -. run fails .-> M[Azure Monitor<br/>Runs Failed metric]
    M --> A[Alert rule<br/>failed runs > 0]
    A --> G[Action group]
    G --> E[Email]
```

| Resource | Name | Purpose |
| --- | --- | --- |
| Resource group | `rg-ais-lab` | Holds the lab resources |
| Logic App (Consumption) | `la-order-monitor` | Calls a website every hour |
| Alert rule | `alert-la-runs-failed` | Fires when a run fails |
| Action group | `ag-ais-lab` | Sends the email |
| Budget | `budget-ais-lab` | Warns about spending |

## The workflow

A Recurrence trigger starts an HTTP `GET` request. The definition is in [`workflow/la-order-monitor.json`](workflow/la-order-monitor.json).

![Workflow in the designer](screenshots/01-workflow-designer.jpg)

## Failure tests

| Test | Result | Duration | What it shows |
| --- | --- | --- | --- |
| Correct URL | 200 | About 1 second | The normal baseline |
| `/status/404` | Failed | 965 ms | Permanent error, so no retry |
| `/status/503` | Failed | 1.47 minutes | Temporary error, so Logic Apps retried before failing |

![Run history showing the 404 and 503 durations](screenshots/02-run-history-404-vs-503.jpg)

## Detecting the failure

The alert checks the **Runs Failed** metric every 5 minutes and fires when the total is greater than 0.

![Alert condition](screenshots/04-alert-condition.jpg)

I caused another 404 at 8:45, and the alert fired at 8:50.

![Alert fired](screenshots/05-alert-fired.jpg)

## Finding the cause

The run history showed that the trigger succeeded and the HTTP action failed with 404 Not Found.

![Failed run](screenshots/03-failed-run-404.jpg)

## Fixing and verifying

I restored the correct URL and ran the workflow again. It returned 200.

![Successful run](screenshots/08-fixed-run-200.jpg)

The alert then resolved, and I closed it.

![Alert closed](screenshots/09-alert-closed.jpg)

## A second problem: the missing email

The alert fired, but no email arrived. I checked one link at a time:

1. The alert history showed that the action group was triggered.
2. The action group was enabled and the email address was verified.
3. The **Test** button returned *Unknown*. [Free subscriptions do not support this test](https://learn.microsoft.com/en-us/answers/questions/5566446/bug-cant-test-action-group-the-error-message-is-em), so the result proved nothing.
4. The *Resolved* email arrived normally at 9:05.

The likely cause is timing, because the address had been verified only 6 minutes before the alert fired. I could not confirm this.

![Action group triggered](screenshots/06-action-group-triggered.jpg)

![Resolved email](screenshots/07-resolved-email.jpg)

## What I learned

- **Read the status code before retrying.** A 404 needs a fix. A 503 may recover by itself.
- **Resolved does not always mean fixed.** If nothing runs, nothing can fail. I confirm with a successful run.
- **Check that a test is valid** before trusting its result.
- **Metrics show that something is wrong.** Run history and logs show why.

## Documents

- [Incident report](docs/incident-report.md)
- [Runbook: Logic App run failed](docs/runbook-logic-app-run-failed.md)

## Cost control

The lab uses the pay-per-operation plan and a budget alert. I disabled the workflow after testing.
