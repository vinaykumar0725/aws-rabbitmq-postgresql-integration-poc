# Service Connectivity and Connection Establishment

## 1. Overview

This document explains how the services communicate with each other in the Amazon MQ RabbitMQ to PostgreSQL integration POC.

The architecture uses AWS Lambda functions to publish and consume messages through Amazon MQ RabbitMQ and perform database operations in PostgreSQL.

The main objective is to establish secure communication between the services, authenticate connections, transfer messages reliably, and execute database operations.

### Services involved

| Service | Component | Responsibility |
|---|---|---|
| AWS Lambda | `rabbitM-producer` | Publishes messages to RabbitMQ |
| Amazon MQ | RabbitMQ broker | Stores and distributes messages |
| AWS Lambda | `rabbitM-to-RDS` | Consumes messages and performs database operations |
| PostgreSQL | `arms_ar_op` | Stores application data |
| AWS Secrets Manager | RabbitMQ secret | Stores RabbitMQ credentials |
| AWS Secrets Manager | PostgreSQL secret | Stores PostgreSQL credentials |
| Amazon VPC | Networking | Provides private network connectivity |
| AWS IAM | Execution roles | Controls access to AWS services |

---

## 2. Overall Architecture

The application follows this communication flow:

```text
                    Application / Test Client
                              |
                              |
                       Invoke Producer
                              |
                              v
                 +------------------------+
                 |    Producer Lambda     |
                 |    rabbitM-producer    |
                 |                        |
                 |    Python + Pika       |
                 +------------------------+
                      |             |
                      |             |
                      v             v
              Secrets Manager   Amazon MQ
              RabbitMQ Secret   RabbitMQ Broker
                                    |
                                    |
                              UserQueue
                                    |
                                    |
                       Lambda Event Source
                             Mapping
                                    |
                                    v
                 +------------------------+
                 |    Consumer Lambda     |
                 |     rabbitM-to-RDS     |
                 |                        |
                 |     Python + pg8000   |
                 +------------------------+
                      |             |
                      |             |
                      v             v
              Secrets Manager   PostgreSQL
              PostgreSQL Secret  arms_ar_op
                                    |
                                    |
                              public schema
                                    |
                          +---------+---------+
                          |                   |
                          v                   v
                    user_details      processed_messages
```

### Communication sequence

1. An application sends a JSON message to the Producer Lambda.
2. Producer Lambda validates the incoming message.
3. Producer Lambda retrieves RabbitMQ credentials from Secrets Manager.
4. Pika establishes a secure connection to Amazon MQ.
5. Producer Lambda publishes the message to `UserQueue`.
6. RabbitMQ stores the message in the durable queue.
7. The Lambda event source mapping retrieves messages from RabbitMQ.
8. Consumer Lambda receives the event.
9. Consumer Lambda retrieves PostgreSQL credentials from Secrets Manager.
10. pg8000 establishes a PostgreSQL connection.
11. Consumer Lambda validates and executes the requested database operation.
12. The transaction is committed after successful processing.
13. A successful Lambda invocation allows the event source mapping to acknowledge the processed delivery.

---

## 3. AWS VPC and Network Connectivity

### 3.1 Purpose of VPC

Amazon VPC provides the network environment used by the AWS services in this POC.

The RabbitMQ broker is configured as a private broker. The Lambda functions use VPC connectivity to access the broker and PostgreSQL endpoint.

The VPC configuration includes:

- VPC
- Private subnets
- Security groups
- Network interfaces
- Route tables
- DNS resolution, where required

### 3.2 Network communication

The main communication paths are:

| Source | Destination | Protocol | Port |
|---|---|---|---|
| Producer Lambda | Amazon MQ RabbitMQ | AMQPS/TLS | 5671 |
| Consumer Lambda | PostgreSQL | PostgreSQL over TCP/TLS | 5432, if configured |
| Producer Lambda | AWS Secrets Manager | HTTPS | 443 |
| Consumer Lambda | AWS Secrets Manager | HTTPS | 443 |
| AWS Lambda service | RabbitMQ broker | Event source mapping | Managed by AWS |

The PostgreSQL port must match the port configured in `ARMSPgCredentials`. Port 5432 is the standard PostgreSQL port.

### 3.3 Security group configuration

Security groups control network traffic between the resources.

The Lambda security group must allow outbound communication to:

- RabbitMQ broker on TCP 5671.
- PostgreSQL endpoint on its configured TCP port.
- AWS Secrets Manager through the configured network path.

The destination security groups or network controls must permit the corresponding inbound connections.

For example:

| Destination | Inbound rule | Source |
|---|---|---|
| RabbitMQ broker | TCP 5671 | Lambda security group |
| PostgreSQL endpoint | TCP 5432, if applicable | Lambda security group |

The actual PostgreSQL port and security group rules must match the database deployment.

### 3.4 DNS resolution

The Producer Lambda connects using the RabbitMQ broker hostname.

The `MQ_HOST` environment variable must contain only the hostname.

Correct:

```text
b-xxxxxxxx-xxxx.mq.us-west-2.amazonaws.com
```

Incorrect:

```text
amqps://b-xxxxxxxx-xxxx.mq.us-west-2.amazonaws.com:5671
```

The protocol and port are configured separately in the Pika connection parameters.

The VPC must have appropriate DNS resolution and DNS hostnames settings for private service connectivity.

---

## 4. Producer Lambda to Amazon MQ Connection

### 4.1 Producer Lambda details

| Configuration | Value |
|---|---|
| Lambda function | rabbitM-producer |
| Runtime | Python 3.13 |
| Architecture | x86_64 |
| Python library | Pika |
| Lambda Layer | pika-layer |
| Broker engine | RabbitMQ |
| Broker port | 5671 |
| Protocol | AMQPS/TLS |
| Queue | UserQueue |

### 4.2 Authentication using Secrets Manager

RabbitMQ credentials are stored in AWS Secrets Manager.

Secret name:

```text
ARMSRabbitMQCredentials
```

Expected secret structure:

```json
{
  "username": "your-rabbitmq-username",
  "password": "your-rabbitmq-password"
}
```

Producer Lambda retrieves the secret using boto3:

```python
secret_response = secrets_client.get_secret_value(
    SecretId=secret_name
)

secret = json.loads(secret_response["SecretString"])

username = secret["username"]
password = secret["password"]
```

This avoids storing RabbitMQ credentials directly in Lambda source code.

### 4.3 Pika connection establishment

Pika is used to establish the connection with RabbitMQ.

```python
import pika
import ssl

ssl_context = ssl.create_default_context()

credentials = pika.PlainCredentials(
    username=username,
    password=password
)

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

connection = pika.BlockingConnection(
    connection_parameters
)
```

### 4.4 Explanation of connection parameters

| Parameter | Description |
|---|---|
| host | RabbitMQ broker hostname |
| port | 5671 for AMQPS |
| virtual_host | RabbitMQ virtual host `/` |
| credentials | RabbitMQ username and password |
| ssl_options | Enables TLS connection |
| heartbeat | Heartbeat interval |
| connection_attempts | Number of connection attempts |
| retry_delay | Delay between connection attempts |
| socket_timeout | Socket connection timeout |

### 4.5 Queue declaration

After establishing the connection, the Producer Lambda creates a channel.

```python
channel = connection.channel()

channel.queue_declare(
    queue="UserQueue",
    durable=True
)
```

The queue is declared as durable so that the queue definition survives a broker restart.

### 4.6 Publisher confirmation

Publisher confirmation is enabled using:

```python
channel.confirm_delivery()
```

The producer then publishes the message:

```python
channel.basic_publish(
    exchange="",
    routing_key="UserQueue",
    body=json.dumps(message),
    properties=pika.BasicProperties(
        delivery_mode=2,
        content_type="application/json",
        message_id=message["message_id"]
    )
)
```

Important properties:

- `exchange=""`: Uses RabbitMQ's default exchange.
- `routing_key="UserQueue"`: Routes the message to the queue.
- `delivery_mode=2`: Marks the message as persistent.
- `content_type`: Identifies the message as JSON.
- `message_id`: Identifies the message.

Publisher confirmation indicates that RabbitMQ accepted the publication. It does not indicate that PostgreSQL processing has completed.

---

## 5. Amazon MQ RabbitMQ to Consumer Lambda Connection

### 5.1 Amazon MQ configuration

| Configuration | Value |
|---|---|
| Broker engine | RabbitMQ |
| Broker name | evbv_mq |
| Broker type | Private broker |
| Region | us-west-2 |
| Queue | UserQueue |
| Protocol | AMQPS |
| Port | 5671 |

RabbitMQ acts as a message broker between the producer and consumer.

It receives messages from the producer and makes them available for consumption.

### 5.2 Lambda event source mapping

The Consumer Lambda is connected to RabbitMQ using an AWS Lambda event source mapping.

The event source mapping is configured with:

- RabbitMQ broker endpoint.
- RabbitMQ credentials.
- Queue name: `UserQueue`.
- Authentication method: BASIC_AUTH.
- Consumer Lambda target.

The Lambda service manages the polling and delivery process.

The Consumer Lambda does not need to establish a separate Pika connection to RabbitMQ in this architecture.

### 5.3 Consumer event structure

The Lambda event contains RabbitMQ messages under `rmqMessagesByQueue`.

A simplified event structure is:

```json
{
  "rmqMessagesByQueue": {
    "UserQueue::/": [
      {
        "basicProperties": {
          "messageId": "MSG-1001"
        },
        "data": "BASE64_ENCODED_JSON_MESSAGE"
      }
    ]
  }
}
```

The actual event may include additional fields.

### 5.4 Message decoding

RabbitMQ message data is Base64 encoded in the Lambda event.

The Consumer Lambda decodes it:

```python
def decode_message(record):

    encoded_data = record["data"]

    decoded_data = base64.b64decode(
        encoded_data,
        validate=True
    ).decode("utf-8")

    return json.loads(decoded_data)
```

This converts the incoming RabbitMQ payload into a Python dictionary.

---

## 6. Consumer Lambda to PostgreSQL Connection

### 6.1 Consumer Lambda details

| Configuration | Value |
|---|---|
| Lambda function | rabbitM-to-RDS |
| Runtime | Python 3.13 |
| Architecture | x86_64 |
| Python library | pg8000 |
| Lambda Layer | pg8000-layer |
| Database | arms_ar_op |
| Schema | public |
| Target table | user_details |

### 6.2 PostgreSQL credentials

Database credentials are stored in AWS Secrets Manager.

Secret name:

```text
ARMSPgCredentials
```

Expected secret structure:

```json
{
  "pg_host": "your-postgresql-host",
  "pg_port": "5432",
  "pg_user": "your-database-user",
  "pg_password": "your-database-password"
}
```

The actual secret contains the configured database endpoint and credentials.

### 6.3 Retrieve PostgreSQL credentials

The Consumer Lambda retrieves the secret:

```python
response = secrets_client.get_secret_value(
    SecretId="ARMSPgCredentials"
)

secret = json.loads(response["SecretString"])
```

### 6.4 Establish PostgreSQL connection

The pg8000 library is used to connect to PostgreSQL.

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

### 6.5 Connection parameter explanation

| Parameter | Description |
|---|---|
| host | PostgreSQL server hostname |
| port | PostgreSQL configured port |
| user | Database username |
| password | Database password |
| database | arms_ar_op |
| ssl_context | Enables TLS certificate verification |
| timeout | Connection timeout |

After establishing the connection, the Consumer Lambda creates a cursor:

```python
cursor = connection.cursor()
```

The cursor executes SQL statements against PostgreSQL.

---

## 7. PostgreSQL Database Objects

The POC uses two tables.

### 7.1 user_details

This table stores the application records.

```sql
CREATE TABLE IF NOT EXISTS public.user_details (
    user_id integer PRIMARY KEY,
    user_name varchar
);
```

Example:

| user_id | user_name |
|---|---|
| 3001 | Vinay |
| 3002 | Rahul |

### 7.2 processed_messages

This table stores processed message IDs to prevent duplicate processing.

```sql
CREATE TABLE IF NOT EXISTS public.processed_messages (
    message_id varchar(100) PRIMARY KEY,
    processed_at timestamp without time zone DEFAULT NOW()
);
```

The primary key ensures that the same message ID cannot be registered more than once.

### 7.3 Why two tables are required

`user_details` stores the actual application data.

`processed_messages` tracks which messages have already been processed.

This helps protect the database against duplicate message deliveries.

---

## 8. End-to-End Message Processing

### 8.1 Message format

The producer sends a JSON message with six required top-level fields.

```json
{
  "message_id": "MSG-1001",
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

### 8.2 INSERT operation

The consumer executes:

```sql
INSERT INTO public.user_details
    (user_id, user_name)
VALUES
    (3001, 'Vinay');
```

### 8.3 UPDATE operation

Example message:

```json
{
  "message_id": "MSG-1002",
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

The consumer executes:

```sql
UPDATE public.user_details
SET user_name = 'Vinay Kumar'
WHERE user_id = 3001;
```

### 8.4 DELETE operation

Example message:

```json
{
  "message_id": "MSG-1003",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 3001
  }
}
```

The consumer executes:

```sql
DELETE FROM public.user_details
WHERE user_id = 3001;
```

---

## 9. Transaction Management and Message Acknowledgement

### 9.1 Database transaction

The Consumer Lambda uses a PostgreSQL transaction for each Lambda invocation.

The processing flow is:

1. Establish PostgreSQL connection.
2. Create cursor.
3. Decode and validate messages.
4. Register each message ID in `processed_messages`.
5. Execute the requested CRUD operation.
6. Commit the transaction after successful processing.
7. Roll back the transaction if processing fails.

Successful transaction:

```python
connection.commit()
```

Failed transaction:

```python
connection.rollback()
```

### 9.2 Duplicate message handling

The consumer registers message IDs using:

```sql
INSERT INTO public.processed_messages (message_id)
VALUES (%s)
ON CONFLICT (message_id) DO NOTHING
RETURNING message_id;
```

If the message ID already exists, the consumer skips the database operation.

Because message registration and the CRUD operation are performed in the same database transaction, a failed operation also rolls back the message registration.

### 9.3 RabbitMQ acknowledgement

The Lambda event source mapping manages RabbitMQ delivery acknowledgements.

The Consumer Lambda does not manually call Pika's `basic_ack()` because it is not directly consuming RabbitMQ messages using Pika.

In general:

- Successful Lambda processing allows the delivery to be acknowledged.
- A failed invocation can cause messages to be redelivered.
- Redelivered messages are protected by the `processed_messages` table when the earlier transaction committed successfully.

The RabbitMQ event source mapping uses at-least-once delivery semantics. Duplicate delivery is therefore possible.

For production, configure and test the event source mapping's batch behavior, retry handling, and dead-letter strategy.

---

## 10. IAM Permissions

The Lambda execution roles must have the permissions required to access AWS resources.

### 10.1 Producer Lambda IAM permissions

The Producer Lambda requires permission to retrieve RabbitMQ credentials.

Example permission:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:us-west-2:ACCOUNT_ID:secret:ARMSRabbitMQCredentials-*"
    }
  ]
}
```

### 10.2 Consumer Lambda IAM permissions

The Consumer Lambda requires permission to retrieve PostgreSQL credentials.

Example permission:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:us-west-2:ACCOUNT_ID:secret:ARMSPgCredentials-*"
    }
  ]
}
```

Both Lambda functions also require suitable VPC execution permissions when configured inside a VPC.

The Consumer Lambda event source mapping requires its configured RabbitMQ authentication and access permissions. The execution role must be configured according to AWS Lambda's Amazon MQ event source mapping requirements.

Replace `ACCOUNT_ID` with the AWS account ID when creating policies. Do not commit real account-specific ARNs or credentials to a public repository.

---

## 11. AWS Secrets Manager Connectivity

Secrets Manager is used to avoid storing sensitive connection details directly in Lambda code.

### RabbitMQ secret

```text
ARMSRabbitMQCredentials
```

Used by:

```text
rabbitM-producer
```

Contains:

- username
- password

### PostgreSQL secret

```text
ARMSPgCredentials
```

Used by:

```text
rabbitM-to-RDS
```

Contains:

- pg_host
- pg_port
- pg_user
- pg_password

The Lambda functions use boto3 to retrieve their respective secrets.

Secrets Manager access must be available through the configured AWS network path. For private subnets without NAT access, use an appropriate Secrets Manager VPC interface endpoint.

If a secret uses a customer-managed KMS key, the relevant Lambda role may also require `kms:Decrypt` permission.

---

## 12. Environment Variables

### Producer Lambda

| Variable | Example |
|---|---|
| MQ_HOST | RabbitMQ broker hostname |
| MQ_SECRET_NAME | ARMSRabbitMQCredentials |
| MQ_QUEUE_NAME | UserQueue |

### Consumer Lambda

The current Consumer Lambda uses fixed values for its database, schema, table and Secrets Manager secret name.

| Setting | Value |
|---|---|
| Database | arms_ar_op |
| Schema | public |
| Table | user_details |
| Secret | ARMSPgCredentials |

For future improvements, these fixed values can be moved into Lambda environment variables or configuration files.

Do not store passwords in environment variables.

---

## 13. Failure Handling

### 13.1 Producer connection failure

Possible causes:

- Incorrect broker hostname.
- Incorrect username or password.
- Incorrect port.
- Missing VPC connectivity.
- Security group restrictions.
- DNS resolution failure.

Recommended checks:

- Verify `MQ_HOST`.
- Verify the broker endpoint.
- Confirm port 5671 is reachable.
- Check RabbitMQ credentials.
- Review Lambda CloudWatch logs.

### 13.2 RabbitMQ publishing failure

Possible causes:

- Broker unavailable.
- Queue declaration failure.
- Authentication failure.
- TLS connection failure.
- Publisher confirmation failure.

The producer raises an exception when publishing fails.

The calling application should handle the failure and use a controlled retry strategy.

### 13.3 Consumer connection failure

Possible causes:

- Incorrect PostgreSQL endpoint.
- Incorrect credentials.
- Database unavailable.
- Security group restrictions.
- Missing network connectivity.
- TLS certificate validation failure.

Recommended checks:

- Verify `ARMSPgCredentials`.
- Confirm PostgreSQL endpoint and port.
- Verify the Lambda security group.
- Check database availability.
- Review CloudWatch logs.

### 13.4 Database operation failure

Examples:

- Duplicate primary key during INSERT.
- Missing record during UPDATE.
- Missing record during DELETE.
- Invalid message structure.
- Unsupported table or column.

The Consumer Lambda rolls back the database transaction and raises the exception.

The event source mapping retry behavior must be considered when handling failures.

---

## 14. Monitoring and Logging

CloudWatch Logs are used to monitor both Lambda functions.

### Producer Lambda

Check:

- RabbitMQ connection establishment.
- Message validation.
- Message publishing.
- Publisher confirmation.
- Connection failures.

### Consumer Lambda

Check:

- Incoming event structure.
- Message decoding.
- Message validation.
- PostgreSQL connection establishment.
- INSERT, UPDATE and DELETE execution.
- Duplicate message detection.
- Transaction commit or rollback.

Example log messages:

```text
RabbitMQ producer started
Message published successfully
```

```text
RabbitMQ generic database consumer started
PostgreSQL connection established
Operation successful
Processing completed
```

Avoid logging passwords, secret values or other sensitive data.

---

## 15. Security Considerations

1. Use TLS for RabbitMQ and PostgreSQL connections.
2. Store credentials in AWS Secrets Manager.
3. Grant least-privilege IAM permissions.
4. Restrict security group traffic to required sources and ports.
5. Validate incoming messages before executing SQL.
6. Use parameterized SQL statements.
7. Restrict database, schema, table and column names using allowlists.
8. Avoid exposing private broker and database endpoints in public repositories.
9. Never commit passwords, secret values or access keys to GitHub.
10. Consider secret rotation and database credential rotation.

---

## 16. Deployment Checklist

### Network configuration

- [ ] VPC created and selected.
- [ ] Required subnets configured.
- [ ] Lambda VPC configuration completed.
- [ ] Security group rules configured.
- [ ] RabbitMQ hostname resolves from Lambda.
- [ ] PostgreSQL endpoint is reachable from Lambda.
- [ ] AWS Secrets Manager network access is available.

### Producer configuration

- [ ] Producer Lambda created.
- [ ] Pika layer attached.
- [ ] RabbitMQ secret created.
- [ ] Producer IAM permissions configured.
- [ ] Environment variables configured.
- [ ] RabbitMQ connection tested.
- [ ] Test message published successfully.

### RabbitMQ configuration

- [ ] Private RabbitMQ broker created.
- [ ] RabbitMQ credentials configured.
- [ ] `UserQueue` created.
- [ ] Queue durability configured.
- [ ] Publisher confirmation tested.

### Consumer configuration

- [ ] Consumer Lambda created.
- [ ] pg8000 layer attached.
- [ ] PostgreSQL secret created.
- [ ] Consumer IAM permissions configured.
- [ ] RabbitMQ event source mapping created.
- [ ] Event source mapping enabled.
- [ ] PostgreSQL connection tested.
- [ ] INSERT operation tested.
- [ ] UPDATE operation tested.
- [ ] DELETE operation tested.
- [ ] Duplicate message handling tested.

### Database configuration

- [ ] `arms_ar_op` database available.
- [ ] `public.user_details` created.
- [ ] `public.processed_messages` created.
- [ ] Primary keys verified.
- [ ] Database connectivity tested.

---

## 17. Current POC Limitations

The current implementation is intentionally limited to one database table.

| Area | Current implementation |
|---|---|
| Database | arms_ar_op |
| Schema | public |
| Table | user_details |
| Operations | INSERT, UPDATE, DELETE |
| Primary key | user_id |
| Duplicate handling | processed_messages table |
| RabbitMQ queue | UserQueue |
| Producer | Pika |
| Consumer | AWS Lambda event source mapping |
| Database driver | pg8000 |

Future enhancements:

- Support multiple tables.
- Support configurable database and schema mappings.
- Add retry and dead-letter queue handling.
- Add structured error logging.
- Add monitoring and alerting.
- Add message status tracking.
- Add improved handling for partial batch failures.
- Introduce a schema registry or message versioning strategy.

---

## 18. Conclusion

This POC demonstrates how AWS Lambda, Amazon MQ RabbitMQ, AWS Secrets Manager, and PostgreSQL can work together to build an asynchronous message-driven integration.

The Producer Lambda publishes messages to RabbitMQ using Pika over AMQPS.

The RabbitMQ event source mapping delivers messages to the Consumer Lambda.

The Consumer Lambda uses pg8000 to connect to PostgreSQL and execute INSERT, UPDATE and DELETE operations.

Secrets Manager provides secure credential storage, IAM controls access to AWS resources, and VPC networking enables private service connectivity.

The architecture separates message publishing from database processing, making it easier to extend the integration with additional consumers, database tables, retry mechanisms and monitoring capabilities.