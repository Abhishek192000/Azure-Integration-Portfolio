# Azure Integration Portfolio

Hands-on labs in Azure Integration Services, with a focus on **platform support**: monitoring, incident response, troubleshooting and documentation.

I am a Network Security TAC Engineer moving into Azure cloud operations. In each lab I build a small system, break it on purpose, find the cause, fix it and write it up.

> These are personal learning labs, not production systems. Failures are simulated.

## Projects

| # | Project | Main topics | Status |
| --- | --- | --- | --- |
| 1 | [Logic Apps monitoring](01-logic-apps-monitoring/README.md) | Run history, 404 and 503 errors, retries, Azure Monitor alerts | Complete |
| 2 | [Logic Apps error handling](02-logic-apps-error-handling/README.md) | Connectors, conditions, scopes, resubmitting runs | Complete |
| 3 | [Service Bus operations](03-service-bus-operations/README.md) | Queues, topics, message locks, dead-letter queue | Complete |
| 4 | Functions and events | Azure Functions, Event Grid, Event Hubs | Planned |
| 5 | API Management support | Policies, authentication, 401, 403, 429 and 500 errors | Planned |
| 6 | Managed file transfer | SFTP, Blob Storage, file triggers, partial files | Planned |
| 7 | Central monitoring | Log Analytics, KQL, Application Insights, dashboard | Planned |
| 8 | Security and networking | Managed identity, Key Vault, RBAC, private endpoints | Planned |
| 9 | Automation | Bicep and CI/CD with GitHub Actions | Planned |
| 10 | End-to-end order flow | API Management, Functions, Service Bus and Logic Apps together | Planned |

## What each project contains

- **README:** the design, the failure tests and the results
- **Screenshots:** evidence from the Azure portal
- **Incident report:** what failed, the timeline, the cause and the fix
- **Runbook:** steps to follow if the problem happens again

## Skills shown so far

- Building a Consumption Logic App
- Reading run history, inputs, outputs and status codes
- Telling permanent errors from temporary ones
- Creating metric alerts and action groups
- Troubleshooting a missing alert notification
- Writing incident reports and runbooks
- Controlling cost with budgets and pay-per-use plans
- Error handling with Try and Catch scopes, run-after and Terminate
- Capturing error details with `result()`
- Choosing between resubmitting a run and starting a new one
- Routing with conditions
- Using the Blob Storage connector and API connections
- Troubleshooting a 403 after a storage key rotation
- Sending, peeking and receiving Service Bus messages with PeekLock
- Investigating and recovering dead-lettered messages
- Monitoring queue backlog and dead-letter counts
- Fanning out messages with topics and subscriptions
