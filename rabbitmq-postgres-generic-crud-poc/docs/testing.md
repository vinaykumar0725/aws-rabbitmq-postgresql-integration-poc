# Test plan

Use a fresh unique `message_id` for each new logical operation.

1. INSERT a new user and verify both tables.
2. UPDATE that user with a new message ID and verify the value changed.
3. DELETE that user with a new message ID and verify the user row is gone while the ledger row remains.
4. Replay an already processed message ID and verify it is skipped.
5. Send an unsupported operation and invalid target values; verify validation rejects them.
6. Simulate a database failure and inspect transaction rollback and event source mapping retry behaviour.
7. Test concurrent deliveries and confirm data consistency.

```sql
SELECT *
FROM public.user_details
WHERE user_id = 3001;

SELECT *
FROM public.processed_messages
WHERE message_id IN (
  'MSG-INSERT-3001',
  'MSG-UPDATE-3001',
  'MSG-DELETE-3001'
)
ORDER BY processed_at;
```

## Confirmed
Direct RabbitMQ INSERT, UPDATE, DELETE, and duplicate detection were confirmed in the POC. Producer-driven generic CRUD and failure/retry/concurrency scenarios must be marked complete only after they are run and observed.
