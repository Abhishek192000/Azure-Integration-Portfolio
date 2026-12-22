# Screenshots

Captures from the Azure portal with account details (email, subscription ID, keys) removed.

| File | Shows |
| --- | --- |
| `01-workflow-try-catch.jpg` | Designer: Try (HTTP 1, Condition, Create blob) and Catch |
| `02-catch-404-terminated.jpg` | Run where Try failed with 404 and Catch terminated the run |
| `03-error-details-output.jpg` | Output of Get error details showing statusCode 404 |
| `04-resubmit-old-url.jpg` | Resubmitted run whose HTTP 1 input still shows `/status/404` |
| `05-condition-true.jpg` | Run where the Condition took the True branch |
| `06-condition-false-201.jpg` | Run where `/status/201` took the False branch |
| `07-blob-files-created.jpg` | The two files in the `lab-output` container |
| `08-blob-403-forbidden.jpg` | Create blob failed with 403 AuthenticationFailed |
| `09-fixed-run-succeeded.jpg` | Run that succeeded after the connection was updated |
