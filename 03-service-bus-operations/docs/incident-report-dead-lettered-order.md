# Incident Report: Order message dead-lettered after repeated failures

> Simulated incident in a personal lab. The receiver failures were simulated by abandoning the message in Service Bus Explorer. Times are IST, 23 December 2026.

| Field | Details |
| --- | --- |
| Severity | Sev 3 - Minor |
| Affected resource | Service Bus queue `orders-queue` (namespace `sb-ais-lab-kadli`) |
| Impact | Order 1001 was not processed and was held in the dead-letter queue |
| Detected by | Dead-letter message count on the queue changed from 0 to 1 |
| Root cause | The receiver failed to process the message 3 times (max delivery count 3) |
| Fix | Message re-sent to the queue after the receiver issue was resolved |
| Status | Closed |

## Timeline

| Time | Event |
| --- | --- |
| 6:22 AM | Order 1001 sent to `orders-queue` |
| About 6:24 to 6:28 AM | Receiver locked the message 3 times without completing it (one lock expired, two abandoned) |
| About 6:28 AM | Service Bus moved the message to the dead-letter queue. Active 0, Dead-letter 1 |
| About 6:30 AM | Message inspected: `MaxDeliveryCountExceeded` |
| About 6:33 AM | Message re-sent to the queue and the original completed in the DLQ. Active 1, Dead-letter 0 |
| 6:35 AM | Receiver completed the message. Active 0, Dead-letter 0 |

## Investigation

1. The queue overview showed **Dead-letter 1**, so a message had failed repeatedly.
2. In Service Bus Explorer, the **Dead-letter** tab held order 1001.
3. Its properties showed `DeadLetterReason = MaxDeliveryCountExceeded` and `deliveryCount = 3`, with the description *"Message could not be consumed after 3 delivery attempts"*.
4. The message body was valid JSON, so the problem was on the receiver side, not in the message.

## Resolution

1. Confirmed the receiver issue was resolved (simulated).
2. Received the dead-lettered message, re-sent it to the main queue, and completed the original in the DLQ.
3. Verified that the receiver then completed the message and both counts returned to 0.

## Prevention

- Alert when the dead-letter message count is greater than 0.
- Alert when the active message count keeps growing, which signals a slow or failed receiver.
- Have the receiver log the order ID and error for every failure, so the cause can be found from logs.
- Use a lock duration longer than normal processing time, or renew the lock, to avoid duplicate deliveries.
