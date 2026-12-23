# Runbook: Dead-letter Messages or Queue Backlog

**Use this when** the dead-letter count on a Service Bus queue or subscription is above 0, or the active message count keeps growing.

## 1. Check the counts

Open the queue or subscription **Overview** and record:

| Count | What it means |
| --- | --- |
| Active | Messages waiting for a receiver. Steady growth means the receiver is slow or down |
| Dead-letter | Messages that failed or expired. Each one needs investigation |
| Scheduled | Messages set to arrive later. Usually not a problem |

## 2. Backlog: is the receiver running?

If the active count is growing:

1. Check that the receiving app (Logic App, Function, service) is enabled and running.
2. Check its run history or logs for errors.
3. Check whether a downstream system it calls is down.

## 3. Dead-letter: find the reason

1. **Service Bus Explorer** > **Dead-letter** tab > **Peek Mode** > **Peek from start**.
2. Open a message > **Message Properties**.
3. Read `DeadLetterReason`, `DeadLetterErrorDescription` and `deliveryCount`.

| Reason | Likely cause | Action |
| --- | --- | --- |
| `MaxDeliveryCountExceeded` | The receiver keeps failing on this message | Check receiver logs and the message body |
| `TTLExpiredException` | The message waited too long (only when expiry dead-lettering is on) | Check why the receiver was slow or down |
| Custom reason | The receiver rejected the message on purpose | Read the reason; often bad data from the sender |

## 4. Fix the cause first

Re-sending before the cause is fixed only sends the message back to the DLQ. Fix the receiver or correct the data first.

## 5. Recover the messages

1. **Receive Mode** > **Receive messages** > **PeekLock**.
2. Select the messages > **Re-send selected messages**.
3. Complete the originals in the DLQ so they are not re-sent twice.

Before re-sending, check whether the receiver already did part of the work, to avoid duplicate orders or payments.

## 6. Verify

1. Active count drops as the receiver processes the messages.
2. Dead-letter count stays at 0.
3. The business result is confirmed in the target system.

## 7. Escalate

Escalate to the receiver's owner if the cause is in their code or system, or if the SLA is at risk. Include the queue name, counts, dead-letter reason and a sample message ID.

## 8. Close

Update the ticket with the cause, the number of messages recovered and the prevention steps.
