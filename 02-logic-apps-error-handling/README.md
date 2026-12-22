# Project 2: Logic Apps Error Handling and Connectors

[Back to portfolio](../README.md)

In Project 1 the workflow simply stopped when a call failed. In this lab I taught it to handle failure itself: catch the error, record the details, report the failure honestly, make decisions, and write to Blob Storage through a connector. Then I broke the connector on purpose and fixed it.

> This is a personal learning lab, not a production system. The failures were simulated. Images are captures of my Azure portal with account details removed.

## Architecture

```mermaid
flowchart TD
    R[Recurrence trigger] --> T
    subgraph T[Try scope]
        H[HTTP 1<br/>GET httpbin.org] --> C{Condition<br/>status code = 200?}
        C -- True --> CP[Compose<br/>Website is healthy] --> B[Create blob V2<br/>Blob Storage connector]
        C -- False --> CF[Compose 1<br/>Unexpected status code]
    end
    T -. runs only if Try failed or timed out .-> K
    subgraph K[Catch scope]
        E[Get error details<br/>result of Try] --> X[Terminate<br/>status Failed]
    end
    B --> S[(Storage account kadli1931<br/>container lab-output)]
```

| Resource | Name | Purpose |
| --- | --- | --- |
| Logic App (Consumption) | `la-order-monitor` | Reused from Project 1 |
| Storage account | `kadli1931` (Standard, LRS) | Holds the files the workflow writes |
| Container | `lab-output` (private) | Folder for the output files |
| API connection | `azureblob` (display name `conn-blob-lab`) | Saved sign-in the connector uses |

The workflow definition, with IDs removed, is in [`workflow/la-order-monitor-v2.json`](workflow/la-order-monitor-v2.json).

![Workflow with Try, Condition and Catch](screenshots/01-workflow-try-catch.jpg)

## Tests and results

| # | Test | Result | What it shows |
| --- | --- | --- | --- |
| 1 | HTTP call to `/status/404` inside Try | Try failed, Catch ran | Catch runs only when Try fails |
| 2 | Same, before adding Terminate | Run showed **Succeeded** | A handled error can hide a failure |
| 3 | Same, after adding Terminate (Failed) | Run showed **Failed** | Alerts on failed runs work again |
| 4 | Resubmit the failed run after fixing the URL | Still failed with the old URL | Resubmit replays the original run |
| 5 | New run after the fix | Succeeded | A new run uses the current workflow |
| 6 | Correct URL, response 200 | True branch ran | Condition routes normal results |
| 7 | `/status/201` | False branch ran, Catch skipped | A decision is not an error |
| 8 | Connector writes a file | File created in `lab-output` | Verified in the target system |
| 9 | Storage key rotated | Create blob 403 AuthenticationFailed | Common connector incident |
| 10 | API connection updated with the new key | Succeeded, file created | Fix confirmed in run history and storage |

## 1. Try and Catch

I put the HTTP call in a **Scope** named **Try** and added a second scope, **Catch**, with **Run after** set to *has failed* and *has timed out*.

With the URI on `/status/404`, Try failed and Catch ran. When Try worked, Catch showed **Skipped**.

![Catch ran after the 404 and terminated the run](screenshots/02-catch-404-terminated.jpg)

## 2. Recording the error and reporting it honestly

In Catch, **Get error details** (a Compose action with `result('Try')`) captures every action in Try with its inputs, outputs and status code. Its output showed `HTTP_1`, the URL and `"statusCode": 404`.

![Error details captured with result()](screenshots/03-error-details-output.jpg)

**Finding:** before I added Terminate, the run was marked **Succeeded**, because a Logic App run takes its status from its last steps and Catch had finished cleanly. An alert on failed runs would never fire. Ending Catch with **Terminate (Failed)**, code `HTTP_FAILED`, made the run show **Failed** again.

## 3. Resubmit vs a new run

After correcting the URL to `/json`, I resubmitted the failed run. The resubmitted run **still failed**. Its HTTP 1 inputs showed the old URL, `/status/404`.

![Resubmitted run still using the old URL](screenshots/04-resubmit-old-url.jpg)

A new run with **Run** succeeded.

| | Resubmit | New run |
| --- | --- | --- |
| Uses | The original run's trigger data and workflow version (as observed in this lab) | The current saved workflow |
| Good for | A problem outside the workflow that is now fixed, such as a 503 | A fix inside the workflow, such as a wrong URL |

Before resubmitting in real systems, check which steps already completed, to avoid duplicate orders or payments.

## 4. Condition

Inside Try, a **Condition** checks whether HTTP 1's status code equals 200.

| URL | Status | Branch | Catch |
| --- | --- | --- | --- |
| `/json` | 200 | True | Skipped |
| `/status/201` | 201 | False | Skipped |

![True branch ran for 200](screenshots/05-condition-true.jpg)

![False branch ran for 201](screenshots/06-condition-false-201.jpg)

Catch handles something that **broke**. A Condition makes a **choice** when nothing is broken. Skipped (grey) steps are not errors.

## 5. Blob Storage connector

In the True branch, **Create blob (V2)** saves the website's reply to `lab-output`.

| Setting | Value |
| --- | --- |
| Storage account | Use connection settings (`kadli1931`) |
| Folder path | `/lab-output` |
| Blob name | `concat('website-', utcNow('yyyyMMdd-HHmmss'), '.json')` |
| Blob content | Body of HTTP 1 |

The expression gives every file a unique name, so nothing is overwritten. `utcNow()` uses UTC: the file `website-20261222-125943.json` was written at 6:29 PM IST.

I confirmed the result in the target system, not only in run history: the file existed in the container and held the expected JSON.

![Files in the lab-output container](screenshots/07-blob-files-created.jpg)

## 6. Incident: 403 AuthenticationFailed after key rotation

To reproduce a common production incident, I rotated the storage account's access key. The next run failed at **Create blob** with **403 Forbidden, AuthenticationFailed**. HTTP 1 had succeeded, so the problem was isolated to the storage connection. The failure bubbled up through the Condition and Try, and Catch ran.

![Create blob failed with 403](screenshots/08-blob-403-forbidden.jpg)

I updated the API connection with the new key (**API connections > azureblob > Edit API connection**) and ran the workflow again. It succeeded and the second file appeared. No file exists for the failed run.

![Run succeeded after the connection was fixed](screenshots/09-fixed-run-succeeded.jpg)

Full details: [incident report](docs/incident-report-403-key-rotation.md).

## What I learned

- **End every Catch with Terminate (Failed).** Otherwise errors are handled silently and alerts never fire.
- **Resubmit replays the past.** Fix outside problems, then resubmit; fix workflow bugs, then start a new run.
- **Check which branch ran,** not just whether the run succeeded.
- **Verify the outcome in the target system.**
- **Keys break connections when they rotate.** Prefer managed identity or Key Vault, and tell the integration team before rotating.
- **Logs use UTC.** Convert IST before matching incidents to logs.

## Documents

- [Incident report: 403 after key rotation](docs/incident-report-403-key-rotation.md)
- [Runbook: connector authentication failure](docs/runbook-connector-auth-failure.md)

## Cost and security

- The storage account uses Standard LRS, the cheapest redundancy, and stores two small files.
- The container is private. The access key was never stored in code, screenshots or this repository.
- I disabled the workflow after testing.
