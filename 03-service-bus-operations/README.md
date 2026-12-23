# Project 3: Service Bus Operations and Message Failure Handling

[Back to portfolio](../README.md)

A hands-on lab on the day-to-day operations work for Azure Service Bus: send and inspect messages, see how message locks work, make a message fail until it is dead-lettered, find out why, recover it, and fan one message out to several receivers with a topic.

> This is a personal learning lab, not a production system. The failures were simulated by hand in Service Bus Explorer. Images are photos of my Azure portal with account details removed.

## Why Service Bus

When one system calls another directly, the call fails if the receiver is down. Service Bus sits in between: the sender drops a message and moves on, and the receiver picks it up when it is ready. If the receiver is down, messages wait safely instead of being lost.

## Architecture

```mermaid
flowchart LR
    S[Sender<br/>e.g. online shop] -->|order message| Q[Queue<br/>orders-queue]
    Q -->|PeekLock| R[Receiver<br/>e.g. SAP]
    Q -. after 3 failed deliveries .-> D[Dead-letter queue]
    S -->|order message| T[Topic<br/>orders-topic]
    T --> B[Subscription<br/>sub-billing]
    T --> W[Subscription<br/>sub-warehouse]
```

| Resource | Name | Settings |
| --- | --- | --- |
| Service Bus namespace | `sb-ais-lab-kadli` | Standard tier (topics need Standard), Central India |
| Queue | `orders-queue` | Max delivery count 3, lock duration 1 minute, time to live 14 days |
| Topic | `orders-topic` | Default settings |
| Subscriptions | `sub-billing`, `sub-warehouse` | Max delivery count 3 |

I set the max delivery count to 3 instead of the default 10 so that dead-lettering happens quickly in the lab.

![Queue created](screenshots/01-queue-created.jpg)

## Tests and results

| # | Test | Result | What it shows |
| --- | --- | --- | --- |
| 1 | Send an order message to the queue | Active messages = 1 | Messages wait until a receiver takes them |
| 2 | Peek the message | Body visible, count still 1 | Peek reads without removing |
| 3 | Receive in PeekLock and wait over 1 minute | Lock expired, message returned | A lock is a time-limited claim |
| 4 | Receive and abandon until delivery count reached 3 | Active 0, Dead-letter 1 | Repeated failures move a message to the DLQ |
| 5 | Inspect the dead-lettered message | `MaxDeliveryCountExceeded` | The reason is stored on the message |
| 6 | Re-send from the DLQ, then complete the original | Active 1, Dead-letter 0 | Recovery after the cause is fixed |
| 7 | Receive and complete | Active 0, Dead-letter 0 | Successful processing deletes the message |
| 8 | Send one message to the topic | Each subscription has 1 message | A topic gives every subscriber its own copy |
| 9 | Complete the copy in `sub-billing` only | Billing 0, warehouse 1 | Subscribers work independently |

## 1. Sending and peeking

I sent `{ "orderId": 1001, "item": "Laptop", "qty": 1 }` from Service Bus Explorer. The queue showed **Active 1**. Peeking showed the body without changing the count.

![Message waiting in the queue](screenshots/02-message-waiting.jpg)

## 2. Message locks

In **PeekLock** mode, a receiver claims a message for the lock duration (1 minute here) and must then:

| Action | Effect |
| --- | --- |
| Complete | Processed; the message is deleted |
| Abandon | Failed; the message returns to the queue and its delivery count goes up |
| Dead-letter | The message is moved to the dead-letter queue on purpose |
| Do nothing | The lock expires and the message returns, which also counts as a delivery |

My first attempt took longer than a minute, so the lock expired before I could abandon it. That still counted as a failed delivery.

![Received message with an expired lock](screenshots/03-message-locked.jpg)

## 3. Dead-lettering a poison message

After the third failed delivery, Service Bus moved the message to the **dead-letter queue**: Active 0, Dead-letter 1. The main queue was free for the next messages.

![Message moved to the dead-letter queue](screenshots/04-dead-lettered.jpg)

The message properties gave the reason: `DeadLetterReason = MaxDeliveryCountExceeded`, *"Message could not be consumed after 3 delivery attempts"*, `deliveryCount = 3`.

![Dead-letter reason on the message](screenshots/05-dead-letter-reason.jpg)

## 4. Recovery

Assuming the receiver's problem was fixed, I received the dead-lettered message, used **Re-send selected messages** to put a copy back in the queue, and then **completed** the original in the DLQ so it would not be re-sent twice.

![Message back in the queue, DLQ empty](screenshots/06-recovered-to-queue.jpg)

Finally I received the message and completed it, as a working receiver would.

![Queue empty after successful processing](screenshots/07-message-completed.jpg)

Full details: [incident report](docs/incident-report-dead-lettered-order.md).

## 5. Topics and subscriptions

A queue gives each message to **one** receiver. A topic gives **every subscription its own copy**. I sent one order to `orders-topic`, and both subscriptions showed one active message.

![One message, two copies](screenshots/08-topic-two-copies.jpg)

I then completed the copy in `sub-billing` only. The copy in `sub-warehouse` was untouched, so one team's delay or outage does not affect the other.

![Billing processed, warehouse still waiting](screenshots/09-subscriptions-independent.jpg)

## What I learned

- **Active and dead-letter counts are the first things to watch.** A growing active count means a slow or failed receiver; any dead-letter message needs investigation.
- **The dead-letter reason tells you where to look.** `MaxDeliveryCountExceeded` points at the receiver, so check its logs and the message body before resubmitting.
- **Re-sending creates a copy.** Complete or remove the original in the DLQ afterwards.
- **Locks expire.** Long processing needs a longer lock duration or lock renewal, or messages are delivered twice.
- **Queue for one receiver, topic for many.**

## Documents

- [Incident report: order dead-lettered after repeated failures](docs/incident-report-dead-lettered-order.md)
- [Runbook: dead-letter messages or queue backlog](docs/runbook-dead-letter-and-backlog.md)

## Cost

The Standard tier has an hourly base charge, so I created the namespace at the start of the session and deleted it at the end, about 36 minutes later.
