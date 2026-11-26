# Architecture

1. A publisher creates a JSON message using the fixed six-field contract.
2. The publisher sends it to the RabbitMQ default exchange (`""`) using routing key `UserQueue`.
3. Amazon MQ routes the message to the durable queue.
4. The Amazon MQ event source mapping polls the queue and invokes `rabbitM-to-RDS`.
5. The consumer decodes and validates the message and checks `processed_messages`.
6. A duplicate message ID is skipped. Otherwise, the allowlisted operation and message-ledger insert are committed in one PostgreSQL transaction.
7. On failure, the transaction is rolled back and the exception is raised for event source mapping failure handling.

```mermaid
flowchart LR
  P["Management Console or Producer Lambda"] --> MQ["Amazon MQ RabbitMQ"]
  MQ --> Q["UserQueue"]
  Q --> ESM["Event source mapping"]
  ESM --> L["rabbitM-to-RDS"]
  L --> V["Validate message and allowlist"]
  V --> D{"Duplicate message_id?"}
  D -->|Yes| S["Skip"]
  D -->|No| T["PostgreSQL transaction"]
  T --> C["INSERT / UPDATE / DELETE"]
  T --> R["Insert processed_messages"]
  C --> DB[("arms_ar_op")]
  R --> DB
```

## Scope
Current target: `arms_ar_op.public.user_details`, columns `user_id` and `user_name`; primary key `user_id`. This is not an arbitrary SQL execution service.
