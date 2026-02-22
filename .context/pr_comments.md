# PR Review - Message queue consumer with dead-letter handling (by Sanjay)

## Reviewer: Priya Menon
---

**Overall:** Good foundation but critical bugs need fixing before merge.

### `MessageConsumer.java`

> **Bug #1:** Consumer acks message before processing completes so if processing fails the message is lost
> This is the higher priority fix. Check the logic carefully and compare against the design doc.

### `DeadLetterRouter.java`

> **Bug #2:** Dead letter router does not increment retry count so messages get retried infinitely
> This is more subtle but will cause issues in production. Make sure to add a test case for this.

---

**Sanjay**
> Acknowledged. I have documented the issues for whoever picks this up.
