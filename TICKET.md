# PLATFORM-2878: Build dead-letter queue handling for message consumer

**Status:** In Progress · **Priority:** High  
**Sprint:** Sprint 25 · **Story Points:** 5
**Reporter:** Vikram Patel (Backend Lead) · **Assignee:** You (Intern)
**Due:** End of sprint (Friday)
**Labels:** `backend`, `java`, `messaging`, `feature`
**Task Type:** Feature Ship

---

## Description

The message consumer processes messages from our queue but currently **drops messages that fail processing**. Your job is to build the Dead Letter Queue (DLQ) router that catches failed messages, categorizes the failure, and routes them for retry or manual review.

The working `MessageConsumer` exists in `MessageConsumer.java`. Implement the TODO items in `DeadLetterRouter.java`.

## Acceptance Criteria

- [ ] Failed messages captured with error details and timestamp
- [ ] Messages categorized: `transient` (retry) vs `permanent` (manual review)
- [ ] Retry logic with configurable max attempts and backoff
- [ ] Dead letter queue holds permanently failed messages
- [ ] `getStatistics()` returns processing counts
- [ ] All unit tests pass
