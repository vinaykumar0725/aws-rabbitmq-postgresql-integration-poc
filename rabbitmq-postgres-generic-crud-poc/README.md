# RabbitMQ to PostgreSQL Generic CRUD POC

A proof of concept that publishes JSON messages to Amazon MQ for RabbitMQ, consumes them with AWS Lambda, and applies INSERT, UPDATE, or DELETE operations to PostgreSQL.

> Scope: the validated consumer is restricted to database `arms_ar_op`, schema `public`, table `user_details`, and columns `user_id` and `user_name`. This is a single-table allowlisted POC, not an unrestricted SQL executor.

## Architecture

```mermaid
flowchart TD
    A["Publisher: RabbitMQ Management Console or Producer Lambda"] -->|"JSON message"| B["Amazon MQ RabbitMQ"]
    B --> C["Durable queue: UserQueue"]
    C --> D["Amazon MQ event source mapping"]
    D --> E["Consumer Lambda: rabbitM-to-RDS"]
    E --> F["Validate six-field message and allowlist"]
    F --> G["Check message_id in processed_messages"]
    G --> H{"Duplicate?"}
    H -->|Yes| I["Skip operation"]
    H -->|No| J["Execute INSERT / UPDATE / DELETE"]
    J --> K["Record message_id in same transaction"]
    K --> L[("PostgreSQL: arms_ar_op")]
    I --> M["Successful handler completion"]
    K --> M
```

## Components

| Component | Purpose |
|---|---|
| Amazon MQ RabbitMQ broker `evbv_mq` | Message broker |
| Queue `UserQueue` | Receives CRUD messages |
| `rabbitM-producer` | Publishes the supplied JSON message |
| `rabbitM-to-RDS` | Consumes messages and executes database operations |
| Amazon MQ event source mapping | Polls RabbitMQ and invokes consumer Lambda |
| Secrets Manager | Stores RabbitMQ and PostgreSQL credentials |
| `public.user_details` | Target data table |
| `public.processed_messages` | Duplicate/idempotency ledger |

## Static message contract

All messages contain the same six top-level fields: `message_id`, `message_desc`, `database_name`, `schema_name`, `table_name`, and `columns`.

### INSERT
```json
{
  "message_id": "MSG-INSERT-3001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {"user_id": 3001, "user_name": "Vinay"}
}
```

### UPDATE
```json
{
  "message_id": "MSG-UPDATE-3001",
  "message_desc": "UPDATE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {"user_id": 3001, "user_name": "Vinay Kumar"}
}
```

### DELETE
```json
{
  "message_id": "MSG-DELETE-3001",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {"user_id": 3001}
}
```

`user_id` is the primary key and identifies the row for UPDATE and DELETE.

## PostgreSQL objects

```sql
CREATE TABLE IF NOT EXISTS public.user_details (
    user_id integer PRIMARY KEY,
    user_name varchar
);

CREATE TABLE IF NOT EXISTS public.processed_messages (
    message_id varchar(100) PRIMARY KEY,
    processed_at timestamp without time zone DEFAULT NOW()
);
```

The consumer records the message ID and performs the data operation in one transaction. A failure rolls back both changes. A previously processed message ID is skipped.

## CRUD rules

| Operation | Behaviour | Required columns |
|---|---|---|
| INSERT | Insert a new row | `user_id`, `user_name` |
| UPDATE | Update `user_name` where `user_id` matches | `user_id`, `user_name` |
| DELETE | Delete where `user_id` matches | `user_id` |

The consumer validates the exact six-field contract, operation, target database/schema/table, and allowed columns. INSERT fails on an existing primary key. UPDATE/DELETE fail if the target row does not exist. DELETE accepts only `user_id`.

## AWS configuration recorded for this POC

| Setting | Value |
|---|---|
| Region | `us-west-2` |
| Broker | `evbv_mq` |
| Queue | `UserQueue` |
| Producer Lambda | `rabbitM-producer` |
| Consumer Lambda | `rabbitM-to-RDS` |
| PostgreSQL database | `arms_ar_op` |
| PostgreSQL secret | `ARMSPgCredentials` |
| RabbitMQ secret | `ARMSRabbitMQCredentials` |
| RabbitMQ TLS port | `5671` |
| RabbitMQ virtual host | `/` |
| Lambda runtime | Python 3.13 |
| Producer dependency | `pika` |
| Consumer dependency | `pg8000` |

Producer environment variables:
- `MQ_HOST`: broker hostname only (no `amqps://` prefix and no `:5671` suffix).
- `MQ_SECRET_NAME`: `ARMSRabbitMQCredentials`.
- `MQ_QUEUE_NAME`: `UserQueue`.

The consumer retrieves PostgreSQL connection details from `ARMSPgCredentials` using keys `pg_host`, `pg_port`, `pg_user`, and `pg_password`. Never commit secret values.

## Repository structure

```text
aws-rabbitmq-postgresql-integration-poc/
│
├── README.md
├── requirements.txt
├── pika-layer.zip
├── pg8000-python313.zip
│
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── testing.md
│   ├── service-connectivity.md
│   └── aws-infrastructure-and-deployment.md
│
├── lambda/
│   ├── producer/
│   │   ├── lambda_function.py
│   │   ├── requirements.txt
│   │   └── README.md
│   │
│   └── consumer/
│       ├── lambda_function.py
│       ├── requirements.txt
│       └── README.md
│
├── examples/
│   ├── insert.json
│   ├── update.json
│   └── delete.json
│
└── output/
    ├── processed_messages.png
    └── user_details.png
```

The two `lambda_function.py` files are intentionally not populated in this documentation package. Copy the exact successfully deployed source from the AWS Lambda console into each matching folder before committing, so the repository does not accidentally contain an outdated or unverified implementation.

## Deployment outline

1. Configure Amazon MQ RabbitMQ and durable queue `UserQueue`.
2. Create the PostgreSQL tables above.
3. Configure producer Lambda networking, Pika layer, environment variables, and permission to read the RabbitMQ secret.
4. Configure consumer Lambda networking, pg8000 layer, and permission to read the PostgreSQL secret.
5. Configure the Amazon MQ RabbitMQ event source mapping for `UserQueue`.
6. Validate direct publishing through RabbitMQ Management Console.
7. Validate producer-driven publishing by invoking `rabbitM-producer` with the same six-field JSON contract.

## Test status

Confirmed during the POC:
- Direct RabbitMQ publish → consumer → PostgreSQL INSERT: passed.
- Direct RabbitMQ publish → consumer → PostgreSQL UPDATE: passed.
- Direct RabbitMQ publish → consumer → PostgreSQL DELETE: passed.
- Duplicate message detection: passed; consumer log showed `New=0, Duplicates=1`.

The producer Lambda previously published messages using the original user-specific payload. A generic six-field producer implementation was subsequently prepared. Confirm that the generic producer code has been deployed and tested before marking producer-driven generic CRUD as complete.

Failure injection, redelivery/retry behaviour, concurrent consumers, and production hardening remain additional validation tasks.

## Security and operational notes

- Use a unique `message_id` for each logical operation.
- Keep database/schema/table/column identifiers allowlisted; never concatenate untrusted identifiers into SQL.
- Parameterize SQL values.
- Do not commit AWS credentials, passwords, secret values, private endpoints, or account identifiers.
- Restrict IAM permissions to the required secrets and VPC networking actions.
- Review retry/failure behaviour, CloudWatch alarms/retention, message schema versioning, and authorization before production use.

## Future enhancements

- Support multiple allowlisted tables and per-table primary-key metadata.
- Add schema versioning and richer data-type validation.
- Define a dead-letter and message-recovery strategy.
- Add automated integration tests for failures, redelivery, duplicate delivery, and concurrency.
- Add structured metrics for operation counts, duplicates, errors, and latency.
