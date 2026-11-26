# pg8000 – PostgreSQL Python Dependency

## 1. Overview

pg8000 is a pure-Python PostgreSQL database driver.

In this POC, pg8000 is used by the AWS Lambda Consumer function (`rabbitM-to-RDS`) to connect to PostgreSQL and execute database operations.

## 2. Purpose

pg8000 is responsible for:

- Establishing a connection to PostgreSQL.
- Authenticating using database credentials retrieved from AWS Secrets Manager.
- Executing SQL statements.
- Performing INSERT operations.
- Performing UPDATE operations.
- Performing DELETE operations.
- Supporting database transactions using commit and rollback.

## 3. Dependency

The dependency is maintained in `requirements.txt`.

```text
pg8000
```

## 4. Installation

### Step 1: Create the layer directory

```powershell
mkdir pg8000-layer
cd pg8000-layer
mkdir python
```

### Step 2: Install pg8000

```powershell
python -m pip install pg8000 -t python/
```

This command installs pg8000 and its required dependencies.

### Step 3: Create the ZIP package

Navigate to the parent directory:

```powershell
cd ..
```

Create the ZIP file:

```powershell
Compress-Archive -Path .\pg8000-layer\python -DestinationPath .\pg8000-layer.zip -Force
```

## 5. AWS Lambda Layer Configuration

Create a Lambda Layer using the following configuration:

| Setting | Value |
|---|---|
| Layer name | pg8000-layer |
| ZIP file | pg8000-layer.zip |
| Runtime | Python 3.13 |
| Architecture | x86_64 |

Attach the created layer to the `rabbitM-to-RDS` Lambda function.

## 6. Project Structure

```text
pg8000-layer/
├── python/
│   ├── pg8000/
│   ├── scramp/
│   ├── asn1crypto/
│   └── *.dist-info/
└── pg8000-layer.zip
```

The exact dependency folders can vary depending on the installed pg8000 version.

The ZIP file must contain the `python/` directory at its root.

## 7. Database Configuration

The Consumer Lambda connects to the following PostgreSQL database:

| Setting | Value |
|---|---|
| Database | arms_ar_op |
| Schema | public |
| Target table | user_details |
| Database driver | pg8000 |
| Port | Retrieved from Secrets Manager |

The database credentials are stored in AWS Secrets Manager.

Secret name:

```text
ARMSPgCredentials
```

Expected secret keys:

```json
{
  "pg_host": "your-postgresql-host",
  "pg_port": "5432",
  "pg_user": "your-database-user",
  "pg_password": "your-database-password"
}
```

Do not commit actual database credentials to GitHub.

## 8. Database Connection Example

The Consumer Lambda uses pg8000 to establish a secure connection:

```python
import pg8000
import ssl

connection = pg8000.connect(
    host=secret["pg_host"],
    port=int(secret["pg_port"]),
    user=secret["pg_user"],
    password=secret["pg_password"],
    database="arms_ar_op",
    ssl_context=ssl.create_default_context(),
    timeout=15
)
```

## 9. Verification

Use the following temporary code to verify the pg8000 installation:

```python
import pg8000

def lambda_handler(event, context):
    return {
        "status": "success",
        "pg8000_version": pg8000.__version__
    }
```

A successful invocation confirms that the pg8000 library is available to the Lambda runtime.

Restore the actual Consumer Lambda code after testing.

## 10. Important Notes

- Do not hardcode database credentials.
- Retrieve credentials from AWS Secrets Manager.
- Ensure Lambda has network connectivity to PostgreSQL.
- Configure appropriate VPC, subnet and security group access.
- Use commit after successful processing.
- Use rollback when database processing fails.
- Keep message processing and idempotency logic in the Consumer Lambda.

## 11. Related Components

- AWS Lambda – Consumer
- Amazon MQ – RabbitMQ
- AWS Secrets Manager
- PostgreSQL – arms_ar_op
- PostgreSQL tables – user_details and processed_messages





# RabbitMQ to PostgreSQL – Consumer Lambda

## 1. Overview

The Consumer Lambda (`rabbitM-to-RDS`) is responsible for consuming messages from an Amazon MQ RabbitMQ queue and performing database operations in PostgreSQL.

It supports three database operations:

- INSERT – Insert a new record.
- UPDATE – Update an existing record using its primary key.
- DELETE – Delete an existing record using its primary key.

The Lambda receives messages through the Amazon MQ RabbitMQ event source mapping, validates the message structure, checks for duplicate messages, and executes the requested database operation.

**Current POC scope:**

| Configuration | Value |
|---|---|
| Lambda function | `rabbitM-to-RDS` |
| Runtime | Python 3.13 |
| AWS Region | `us-west-2` |
| RabbitMQ Queue | `UserQueue` |
| PostgreSQL Database | `arms_ar_op` |
| PostgreSQL Schema | `public` |
| Target Table | `user_details` |
| Primary Key | `user_id` |

---

## 2. Architecture

```text
Amazon MQ – RabbitMQ
        |
        v
    UserQueue
        |
        v
Amazon MQ Event Source Mapping
        |
        v
Consumer Lambda
   rabbitM-to-RDS
        |
        v
Decode Base64 Message
        |
        v
Validate JSON Message
        |
        v
Check Duplicate Message ID
        |
        +----------------------+
        |                      |
        v                      v
   Duplicate?              New Message
        |                      |
        v                      v
   Skip Message          Identify Operation
                               |
                    +----------+----------+
                    |          |          |
                    v          v          v
                  INSERT     UPDATE     DELETE
                    |          |          |
                    +----------+----------+
                               |
                               v
                         PostgreSQL
                         arms_ar_op
                               |
                    +----------+----------+
                    |                     |
                    v                     v
                user_details       processed_messages
```

### Components

| Component | Responsibility |
|---|---|
| Amazon MQ RabbitMQ | Message broker |
| UserQueue | Stores incoming messages |
| Event Source Mapping | Delivers messages to Lambda |
| Consumer Lambda | Validates and processes messages |
| Secrets Manager | Stores PostgreSQL credentials |
| PostgreSQL | Stores application data and message history |

---

## 3. Standard Message Format

The consumer expects a JSON message containing exactly six top-level fields.

| Field | Description |
|---|---|
| `message_id` | Unique identifier for duplicate detection |
| `message_desc` | Database operation: INSERT, UPDATE, DELETE |
| `database_name` | Target database |
| `schema_name` | Target schema |
| `table_name` | Target table |
| `columns` | JSON object containing column names and values |

### 3.1 INSERT Message

```json
{
  "message_id": "MSG-INSERT-3001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 3001,
    "user_name": "Vinay"
  }
}
```

Expected SQL operation:

```sql
INSERT INTO public.user_details
    (user_id, user_name)
VALUES
    (3001, 'Vinay');
```

### 3.2 UPDATE Message

```json
{
  "message_id": "MSG-UPDATE-3001",
  "message_desc": "UPDATE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 3001,
    "user_name": "Vinay Kumar"
  }
}
```

Expected SQL operation:

```sql
UPDATE public.user_details
SET user_name = 'Vinay Kumar'
WHERE user_id = 3001;
```

The `user_id` primary key identifies the record to update.

### 3.3 DELETE Message

```json
{
  "message_id": "MSG-DELETE-3001",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 3001
  }
}
```

Expected SQL operation:

```sql
DELETE FROM public.user_details
WHERE user_id = 3001;
```

---

## 4. PostgreSQL Database Structure

The consumer interacts with two PostgreSQL tables.

### 4.1 Target Table – user_details

```sql
CREATE TABLE IF NOT EXISTS public.user_details (
    user_id integer PRIMARY KEY,
    user_name varchar
);
```

| Column | Data Type | Constraint |
|---|---|---|
| user_id | integer | PRIMARY KEY, NOT NULL |
| user_name | varchar | Nullable |

This table stores the actual user records.

### 4.2 Message Tracking Table – processed_messages

```sql
CREATE TABLE IF NOT EXISTS public.processed_messages (
    message_id varchar(100) PRIMARY KEY,
    processed_at timestamp without time zone DEFAULT NOW()
);
```

| Column | Data Type | Constraint |
|---|---|---|
| message_id | varchar(100) | PRIMARY KEY, NOT NULL |
| processed_at | timestamp | Default NOW() |

This table maintains a record of successfully processed message IDs.

---

## 5. Consumer Processing Workflow

### Step 1 – Receive RabbitMQ Message

The Lambda receives RabbitMQ messages through the event source mapping.

It reads records from:

```python
event.get("rmqMessagesByQueue", {})
```

### Step 2 – Decode Message

RabbitMQ event records contain Base64-encoded message data.

The consumer decodes the message and converts it into a JSON object.

```python
base64.b64decode(
    encoded_data,
    validate=True
).decode("utf-8")
```

### Step 3 – Validate Message

The `validate_message()` function verifies:

- Exactly six required top-level fields are present.
- Message ID is valid and does not exceed 100 characters.
- Operation is INSERT, UPDATE, or DELETE.
- Database is `arms_ar_op`.
- Schema is `public`.
- Table is `user_details`.
- Only `user_id` and `user_name` are permitted.
- `user_id` is an integer.
- `user_name` is required for INSERT and UPDATE.
- DELETE accepts only `user_id`.

Invalid messages raise an exception.

### Step 4 – Establish PostgreSQL Connection

The consumer retrieves database credentials from AWS Secrets Manager.

Secret name:

`ARMSPgCredentials`

Expected JSON keys:

```json
{
  "pg_host": "YOUR_DATABASE_HOST",
  "pg_port": "5432",
  "pg_user": "YOUR_DATABASE_USER",
  "pg_password": "YOUR_DATABASE_PASSWORD"
}
```

The connection is established using:

- `pg8000`
- SSL context
- Connection timeout of 15 seconds

The database name is configured as `arms_ar_op`.

### Step 5 – Duplicate Message Detection

The `register_message()` function attempts to insert the incoming message ID into `processed_messages`.

```sql
INSERT INTO public.processed_messages (message_id)
VALUES (%s)
ON CONFLICT (message_id) DO NOTHING
RETURNING message_id;
```

If the message ID already exists, the insert returns no row.

The consumer identifies the message as a duplicate and skips the database operation.

### Step 6 – Execute Database Operation

The `execute_database_operation()` function identifies the requested operation.

| Operation | Database Action |
|---|---|
| INSERT | Inserts a new user |
| UPDATE | Updates the username using user_id |
| DELETE | Deletes the user using user_id |

SQL values are passed through parameterized queries.

### Step 7 – Commit Transaction

After successful processing, the consumer commits the PostgreSQL transaction.

Both the business data operation and message tracking insertion are committed together.

If an exception occurs:

1. The transaction is rolled back.
2. The error is logged.
3. The exception is raised to Lambda.

This prevents a failed database operation from leaving its message ID committed as successfully processed.

### Step 8 – Close Database Resources

The consumer closes the database cursor and connection in the `finally` block.

---

## 6. Duplicate Message Handling

The consumer implements idempotency using the `message_id` field.

Example:

The same message is published twice:

```json
{
  "message_id": "MSG-INSERT-3001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 3001,
    "user_name": "Vinay"
  }
}
```

First delivery:

- Message ID is not present.
- Consumer registers the message ID.
- INSERT operation is executed.
- Transaction is committed.

Second delivery:

- Message ID already exists.
- Consumer identifies the duplicate.
- INSERT operation is skipped.
- Existing database record remains unchanged.

Expected CloudWatch log:

```text
Duplicate message skipped: MSG-INSERT-3001

Processing completed. New=0, Duplicates=1
```

---

## 7. Error Handling

The consumer handles the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| Invalid JSON | Processing fails |
| Missing required fields | Validation fails |
| Unsupported operation | Message rejected |
| Unauthorized database/schema/table | Message rejected |
| Unsupported column | Message rejected |
| Duplicate message ID | Operation skipped |
| Duplicate primary key during INSERT | Transaction rolled back |
| UPDATE user does not exist | Transaction rolled back |
| DELETE user does not exist | Transaction rolled back |
| PostgreSQL connection failure | Exception raised |
| SQL execution failure | Transaction rolled back |

Lambda raises processing errors so the Amazon MQ event source mapping can apply its configured failure and retry behaviour.

The exact redelivery behaviour should be validated against the deployed event source mapping configuration.

---

## 8. Python Dependencies

The consumer uses the following Python libraries:

| Library | Purpose |
|---|---|
| boto3 | AWS Secrets Manager access |
| pg8000 | PostgreSQL connectivity |
| base64 | Decode RabbitMQ message payload |
| json | Parse JSON messages |
| ssl | Secure PostgreSQL connection |
| logging | CloudWatch application logging |
| os | Environment and runtime utilities |

`boto3`, `base64`, `json`, `ssl`, `logging`, and `os` are available through the Python runtime or AWS Lambda environment. The external PostgreSQL driver dependency is `pg8000`.

The POC uses a Lambda layer containing `pg8000`.

---

## 9. Lambda Configuration

| Configuration | Value |
|---|---|
| Function Name | rabbitM-to-RDS |
| Runtime | Python 3.13 |
| Architecture | x86_64 |
| Memory | 128 MB |
| Dependency Layer | pg8000 |
| Database Secret | ARMSPgCredentials |
| Database | arms_ar_op |
| Queue | UserQueue |
| Event Source | Amazon MQ RabbitMQ |
| Authentication | BASIC_AUTH |

The Lambda execution role requires permissions to retrieve the PostgreSQL secret and manage the required VPC networking interfaces.

---

## 10. CloudWatch Logging

The consumer logs important processing events.

Example successful INSERT:

```text
RabbitMQ generic database consumer started

Retrieving PostgreSQL credentials

PostgreSQL connection established

Processing queue: UserQueue::/

Received message_id=MSG-INSERT-3001
operation=INSERT user_id=3001

Operation successful:
message_id=MSG-INSERT-3001 operation=INSERT

Processing completed. New=1, Duplicates=0

Consumer execution completed
```

Example duplicate message:

```text
Duplicate message skipped: MSG-INSERT-3001

Processing completed. New=0, Duplicates=1
```

CloudWatch log group:

```text
/aws/lambda/rabbitM-to-RDS
```

---

## 11. Testing and Validation

The following operations were tested by publishing messages directly through the RabbitMQ Management Console.

| Test Case | Description | Result |
|---|---|---|
| INSERT | Insert a new user record | Passed |
| UPDATE | Update an existing username | Passed |
| DELETE | Delete an existing user | Passed |
| Duplicate detection | Publish the same message ID again | Passed |
| Message tracking | Verify message IDs in processed_messages | Passed |

### PostgreSQL verification queries

Verify target records:

```sql
SELECT *
FROM public.user_details
ORDER BY user_id;
```

Verify processed messages:

```sql
SELECT *
FROM public.processed_messages
ORDER BY processed_at DESC;
```

---

## 12. Current Limitations and Future Enhancements

### Current limitations

- Only one PostgreSQL database is supported.
- Only one schema and target table are supported.
- Only two columns are allowed.
- UPDATE modifies only `user_name`.
- DELETE uses only `user_id`.
- UPDATE and DELETE fail when the target record does not exist.
- The consumer does not dynamically execute arbitrary SQL.

### Future enhancements

- Support multiple PostgreSQL tables using an allowlisted table registry.
- Support different primary keys for different tables.
- Support additional database column types.
- Add partial-column updates.
- Add message schema versioning.
- Implement and validate a dead-letter/recovery strategy.
- Test concurrent consumers and database transaction behaviour.
- Add CloudWatch metrics and alarms.

---

## 13. Summary

The Consumer Lambda provides a controlled mechanism for processing database-operation messages from RabbitMQ and applying them to PostgreSQL.

It supports INSERT, UPDATE, and DELETE operations using a consistent six-field JSON message structure.

The implementation includes message validation, duplicate detection, parameterized SQL execution, transaction management, Secrets Manager integration, and CloudWatch logging.

The current implementation has been validated for direct RabbitMQ-to-PostgreSQL CRUD operations and duplicate message handling.

**Project flow:**

RabbitMQ → Amazon MQ Event Source Mapping → AWS Lambda Consumer → PostgreSQL
