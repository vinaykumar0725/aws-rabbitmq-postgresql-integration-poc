# Pika – RabbitMQ Python Dependency

## 1. Overview

Pika is a Python library used to communicate with RabbitMQ brokers.

In this POC, Pika is used by the AWS Lambda Producer function (`rabbitM-producer`) to connect to Amazon MQ RabbitMQ and publish messages to the `UserQueue`.

## 2. Purpose

Pika is responsible for:

- Establishing a connection with Amazon MQ RabbitMQ.
- Connecting securely using TLS.
- Authenticating with RabbitMQ credentials retrieved from AWS Secrets Manager.
- Declaring a durable queue.
- Publishing JSON messages to RabbitMQ.
- Enabling publisher confirmations.
- Publishing persistent messages.

## 3. Dependency

The dependency is maintained in `requirements.txt`.

```text
pika
```

## 4. Installation

### Step 1: Create the layer directory

```powershell
mkdir pika-layer
cd pika-layer
mkdir python
```

### Step 2: Install Pika

```powershell
python -m pip install pika -t python/
```

### Step 3: Create the ZIP package

Navigate to the parent directory:

```powershell
cd ..
```

Create the ZIP file:

```powershell
Compress-Archive -Path .\pika-layer\python -DestinationPath .\pika-layer.zip -Force
```

## 5. AWS Lambda Layer Configuration

Create a Lambda Layer using the following configuration:

| Setting | Value |
|---|---|
| Layer name | pika-layer |
| ZIP file | pika-layer.zip |
| Runtime | Python 3.13 |
| Architecture | x86_64 |

Attach the created layer to the `rabbitM-producer` Lambda function.

## 6. Project Structure

```text
pika-layer/
├── python/
│   ├── pika/
│   └── pika-*.dist-info/
└── pika-layer.zip
```

The ZIP file must contain the `python/` directory at its root.

## 7. Environment Variables

The Producer Lambda uses the following environment variables:

| Variable | Description |
|---|---|
| MQ_HOST | Amazon MQ broker hostname without protocol or port |
| MQ_SECRET_NAME | ARMSRabbitMQCredentials |
| MQ_QUEUE_NAME | UserQueue |

RabbitMQ credentials are retrieved securely from AWS Secrets Manager.

## 8. Connection Configuration

The Producer Lambda uses:

- Host: Amazon MQ broker hostname
- Port: 5671
- Protocol: AMQPS/TLS
- Virtual host: /
- Authentication: RabbitMQ username and password
- Queue: UserQueue

## 9. Verification

Use the following temporary code to verify the Pika installation:

```python
import pika

def lambda_handler(event, context):
    return {
        "status": "success",
        "pika_version": pika.__version__
    }
```

A successful invocation confirms that the Pika library is available to the Lambda runtime.

Restore the actual Producer Lambda code after testing.

## 10. Important Notes

- Do not include RabbitMQ credentials in source code.
- Store credentials in AWS Secrets Manager.
- Use the broker hostname without `amqps://` or `:5671` in `MQ_HOST`.
- Ensure the Lambda function has network access to the private Amazon MQ broker.
- Publisher confirmation indicates that RabbitMQ accepted the publication. It does not confirm PostgreSQL insertion.

## 11. Related Components

- AWS Lambda – Producer
- Amazon MQ – RabbitMQ
- AWS Secrets Manager
- RabbitMQ queue – UserQueue




# RabbitMQ – Producer Lambda

## 1. Overview

The Producer Lambda (`rabbitM-producer`) is responsible for publishing database-operation messages to Amazon MQ RabbitMQ.

It accepts a JSON event containing database operation details, validates the message structure and target configuration, establishes a secure connection to RabbitMQ, and publishes the complete JSON message to the configured queue.

The producer supports three database operations:

- INSERT – Insert a new record.
- UPDATE – Update an existing record.
- DELETE – Delete an existing record.

The producer does not directly connect to PostgreSQL or execute SQL statements. Its responsibility is to validate and publish messages to RabbitMQ.

**Current POC scope:**

| Configuration | Value |
|---|---|
| Lambda Function | `rabbitM-producer` |
| Runtime | Python 3.13 |
| AWS Region | `us-west-2` |
| RabbitMQ Broker | `evbv_mq` |
| RabbitMQ Queue | `UserQueue` |
| RabbitMQ Port | `5671` |
| Virtual Host | `/` |
| Database | `arms_ar_op` |
| Schema | `public` |
| Target Table | `user_details` |

---

## 2. Architecture

```text
       Event / JSON Input
               |
               v
       Producer Lambda
        rabbitM-producer
               |
               v
        Validate Message
               |
               v
      Validate Operation
      INSERT / UPDATE / DELETE
               |
               v
     Retrieve RabbitMQ Credentials
       AWS Secrets Manager
               |
               v
       Establish SSL Connection
          Amazon MQ
               |
               v
       Declare Durable Queue
          UserQueue
               |
               v
       Enable Publisher Confirm
               |
               v
        Publish JSON Message
               |
               v
       Amazon MQ RabbitMQ
               |
               v
           UserQueue
               |
               v
       Consumer Lambda
        rabbitM-to-RDS
               |
               v
           PostgreSQL
```

### Components

| Component | Responsibility |
|---|---|
| Producer Lambda | Accepts and validates incoming JSON messages |
| AWS Secrets Manager | Stores RabbitMQ authentication credentials |
| Pika | Establishes RabbitMQ connection and publishes messages |
| SSL | Secures the RabbitMQ connection |
| Amazon MQ | Hosts the RabbitMQ broker |
| UserQueue | Receives the published messages |
| Consumer Lambda | Processes the messages and executes database operations |

---

## 3. Standard Message Format

The producer accepts a JSON message containing exactly six top-level fields.

| Field | Description |
|---|---|
| `message_id` | Unique message identifier |
| `message_desc` | Database operation: INSERT, UPDATE, DELETE |
| `database_name` | Target database name |
| `schema_name` | Target schema name |
| `table_name` | Target table name |
| `columns` | JSON object containing column names and values |

### 3.1 INSERT Message

```json
{
  "message_id": "PROD-INSERT-4001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay Producer"
  }
}
```

### 3.2 UPDATE Message

```json
{
  "message_id": "PROD-UPDATE-4001",
  "message_desc": "UPDATE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay Updated Through Producer"
  }
}
```

### 3.3 DELETE Message

```json
{
  "message_id": "PROD-DELETE-4001",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001
  }
}
```

---

## 4. Message Validation

The `validate_message()` function validates the incoming event before publishing it to RabbitMQ.

### Validation rules

| Validation | Rule |
|---|---|
| Message format | Must be a JSON object |
| Required fields | Exactly six fields |
| `message_id` | Non-empty string, maximum 100 characters |
| `message_desc` | INSERT, UPDATE, or DELETE |
| `database_name` | Must be `arms_ar_op` |
| `schema_name` | Must be `public` |
| `table_name` | Must be `user_details` |
| Allowed columns | `user_id`, `user_name` |
| `user_id` | Must be an integer |
| INSERT | Requires `user_id` and `user_name` |
| UPDATE | Requires `user_id` and `user_name` |
| DELETE | Accepts only `user_id` |

The operation is converted to uppercase before publishing.

For example, `insert`, `Insert`, and `INSERT` are normalized to `INSERT`.

If validation fails, the producer raises an exception and does not publish the message.

---

## 5. RabbitMQ Credential Management

The producer retrieves RabbitMQ credentials from AWS Secrets Manager.

Secret name:

`ARMSRabbitMQCredentials`

Expected secret structure:

```json
{
  "username": "YOUR_RABBITMQ_USERNAME",
  "password": "YOUR_RABBITMQ_PASSWORD"
}
```

The producer uses the following code:

```python
secret_response = secrets_client.get_secret_value(
    SecretId=secret_name
)

secret = json.loads(secret_response["SecretString"])

username = secret["username"]
password = secret["password"]
```

This avoids hardcoding RabbitMQ credentials in the Lambda source code.

---

## 6. RabbitMQ Connection Configuration

The producer establishes a secure connection to Amazon MQ using Pika.

### Connection parameters

| Parameter | Value |
|---|---|
| Host | MQ_HOST environment variable |
| Port | 5671 |
| Virtual Host | `/` |
| Authentication | PlainCredentials |
| SSL | Enabled |
| Heartbeat | 60 seconds |
| Connection Attempts | 3 |
| Retry Delay | 2 seconds |
| Socket Timeout | 10 seconds |

### SSL configuration

```python
ssl_context = ssl.create_default_context()

credentials = pika.PlainCredentials(
    username=username,
    password=password
)
```

The RabbitMQ connection uses:

```python
connection_parameters = pika.ConnectionParameters(
    host=mq_host,
    port=5671,
    virtual_host="/",
    credentials=credentials,
    ssl_options=pika.SSLOptions(ssl_context),
    heartbeat=60,
    connection_attempts=3,
    retry_delay=2,
    socket_timeout=10
)
```

**Important:** The `MQ_HOST` value must contain only the broker hostname.

Do not include:

- `amqps://`
- `:5671`

The port is already configured separately in the connection parameters.

---

## 7. Queue Declaration

The producer declares the RabbitMQ queue before publishing.

```python
channel.queue_declare(
    queue=queue_name,
    durable=True
)
```

The queue configuration is:

| Property | Value |
|---|---|
| Queue Name | `UserQueue` |
| Durable | True |
| Auto Delete | Not enabled by this declaration |

A durable queue helps preserve the queue definition across broker restarts.

---

## 8. Publisher Confirmation

The producer enables publisher confirmations:

```python
channel.confirm_delivery()
```

This allows the producer to receive confirmation from RabbitMQ that the broker accepted the published message.

The producer publishes the message using:

```python
channel.basic_publish(
    exchange="",
    routing_key=queue_name,
    body=json.dumps(message),
    properties=pika.BasicProperties(
        delivery_mode=2,
        content_type="application/json",
        message_id=message["message_id"]
    )
)
```

### Publishing configuration

| Property | Value |
|---|---|
| Exchange | Default exchange (`""`) |
| Routing Key | `UserQueue` |
| Message Body | JSON |
| Content Type | `application/json` |
| Delivery Mode | 2 – Persistent |
| Message ID | Unique message ID from JSON |

The default exchange routes the message to the queue whose name matches the routing key.

Persistent delivery mode marks the message as persistent, while the durable queue preserves the queue definition.

---

## 9. AWS Lambda Environment Variables

The producer requires the following environment variables:

| Variable | Description | Value |
|---|---|---|
| `MQ_HOST` | RabbitMQ broker hostname | Broker hostname only |
| `MQ_SECRET_NAME` | RabbitMQ credentials secret | `ARMSRabbitMQCredentials` |
| `MQ_QUEUE_NAME` | Target RabbitMQ queue | `UserQueue` |

If `MQ_QUEUE_NAME` is not provided, the code defaults to `UserQueue`.

---

## 10. Python Dependencies

| Library | Purpose |
|---|---|
| `json` | Serialize JSON messages |
| `os` | Read environment variables |
| `boto3` | Retrieve credentials from AWS Secrets Manager |
| `pika` | Connect to RabbitMQ and publish messages |
| `ssl` | Configure secure RabbitMQ connections |
| `logging` | Generate application logs |

The external dependency is `pika`, provided through the existing Lambda layer.

---

## 11. Lambda IAM and Networking Requirements

The Producer Lambda requires:

- Permission to retrieve `ARMSRabbitMQCredentials` from AWS Secrets Manager.
- VPC connectivity to the private Amazon MQ broker.
- Security group rules allowing outbound connectivity to RabbitMQ TLS port `5671`.
- Required Lambda VPC networking permissions through its execution role.

The Lambda uses the existing VPC and security group configuration established for the POC.

---

## 12. Producer Execution Workflow

### Step 1 – Receive JSON Event

The producer receives the six-field message as the Lambda test event or invocation payload.

### Step 2 – Validate Message

The `validate_message()` function checks the message structure, operation, target database, schema, table, and columns.

### Step 3 – Read Environment Variables

The producer retrieves:

- RabbitMQ hostname.
- RabbitMQ secret name.
- Queue name.

### Step 4 – Retrieve Credentials

RabbitMQ username and password are retrieved from Secrets Manager.

### Step 5 – Establish Secure Connection

Pika creates an SSL connection to Amazon MQ on port `5671`.

### Step 6 – Declare Queue

The producer declares the durable `UserQueue`.

### Step 7 – Enable Publisher Confirmation

The producer enables RabbitMQ publisher confirmations.

### Step 8 – Publish Message

The complete validated JSON message is serialized and published to `UserQueue`.

### Step 9 – Return Response

On successful publication, the Lambda returns HTTP-style status code `200` and a success response containing the queue name and published data.

### Step 10 – Close Connection

The RabbitMQ connection is closed in the `finally` block.

---

## 13. Successful Lambda Response

Example response:

```json
{
  "statusCode": 200,
  "body": {
    "status": "success",
    "message": "Message published successfully",
    "queue": "UserQueue",
    "data": {
      "message_id": "PROD-INSERT-4001",
      "message_desc": "INSERT",
      "database_name": "arms_ar_op",
      "schema_name": "public",
      "table_name": "user_details",
      "columns": {
        "user_id": 4001,
        "user_name": "Vinay Producer"
      }
    }
  }
}
```

The actual Lambda response contains `body` as a JSON-serialized string.

---

## 14. Error Handling and Logging

The producer logs the following events:

- RabbitMQ producer started.
- Message validation.
- RabbitMQ publishing success.
- RabbitMQ publishing failures.

If an exception occurs, the producer logs the exception and raises it.

```python
except Exception:
    logger.exception("RabbitMQ publishing failed")
    raise
```

The RabbitMQ connection is closed in the `finally` block if it remains open.

### CloudWatch Log Group

```text
/aws/lambda/rabbitM-producer
```

---

## 15. Testing

The producer can be tested directly using the AWS Lambda Test tab.

### Test Event: INSERT

```json
{
  "message_id": "PROD-INSERT-4001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay Producer"
  }
}
```

### Test Event: UPDATE

```json
{
  "message_id": "PROD-UPDATE-4001",
  "message_desc": "UPDATE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay Updated Through Producer"
  }
}
```

### Test Event: DELETE

```json
{
  "message_id": "PROD-DELETE-4001",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001
  }
}
```

After publishing, verify that:

1. The producer Lambda returns a successful response.
2. RabbitMQ receives the message in `UserQueue`.
3. The consumer Lambda processes the message.
4. PostgreSQL reflects the requested operation.
5. The message ID is recorded in `processed_messages`.

---

## 16. Current Limitations and Future Enhancements

### Current limitations

- Supports one database, schema, and table.
- Supports only `user_id` and `user_name`.
- Does not execute database operations itself.
- Does not directly verify PostgreSQL processing results.
- Message delivery confirmation from RabbitMQ does not guarantee that the consumer completed the database operation.

### Future enhancements

- Support multiple allowlisted tables.
- Add message schema versioning.
- Add structured logging and metrics.
- Add producer-side retry and recovery handling.
- Add correlation IDs and traceability.
- Add automated integration tests.
- Add monitoring for publishing failures and message backlog.

---

## 17. Summary

The Producer Lambda provides a controlled mechanism for publishing database-operation messages to Amazon MQ RabbitMQ.

It accepts a standardized six-field JSON message, validates the requested operation and target, retrieves credentials securely from AWS Secrets Manager, establishes an SSL connection, and publishes a persistent message to `UserQueue` with publisher confirmation enabled.

The Consumer Lambda (`rabbitM-to-RDS`) receives the published message through the Amazon MQ event source mapping and performs the corresponding PostgreSQL operation.

**End-to-end architecture:**

Producer Lambda → Amazon MQ RabbitMQ → UserQueue → Consumer Lambda → PostgreSQL
