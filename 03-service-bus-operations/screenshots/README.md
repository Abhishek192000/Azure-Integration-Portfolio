# Screenshots

Photos of the Azure portal with account details (email, subscription ID) removed.

| File | Shows |
| --- | --- |
| `01-queue-created.jpg` | `orders-queue` created, all counts 0 |
| `02-message-waiting.jpg` | Queue overview with 1 active message and max delivery count 3 |
| `03-message-locked.jpg` | Message received in PeekLock, body visible, lock expired |
| `04-dead-lettered.jpg` | Active 0, Dead-letter 1 after 3 failed deliveries |
| `05-dead-letter-reason.jpg` | Properties showing `MaxDeliveryCountExceeded` |
| `06-recovered-to-queue.jpg` | Active 1, Dead-letter 0 after re-sending |
| `07-message-completed.jpg` | Active 0, Dead-letter 0 after completing |
| `08-topic-two-copies.jpg` | One topic message, one copy in each subscription |
| `09-subscriptions-independent.jpg` | Billing completed its copy, warehouse still waiting |
