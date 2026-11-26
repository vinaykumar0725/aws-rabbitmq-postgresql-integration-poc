# AWS Infrastructure Setup and Deployment Guide
## Amazon MQ (RabbitMQ) → AWS Lambda → PostgreSQL

## 1. Project Overview

This document explains the step-by-step process of creating and configuring the AWS infrastructure required for the RabbitMQ to PostgreSQL integration POC.

The implementation uses Amazon MQ with the RabbitMQ engine, AWS Lambda functions, AWS Secrets Manager, IAM roles, Lambda Layers, Amazon VPC and PostgreSQL.

The deployment is performed through the AWS Management Console.

### Architecture components

| Component | Name / Configuration |
|---|---|
| AWS Region | us-west-2 |
| VPC | One dedicated or existing VPC |
| Security Group | One shared security group |
| Amazon MQ Broker | evbv_mq |
| Broker Engine | RabbitMQ |
| Broker Type | Private broker |
| RabbitMQ Queue | UserQueue |
| Producer Lambda | rabbitM-producer |
| Consumer Lambda | rabbitM-to-RDS |
| Producer Layer | pika-layer |
| Consumer Layer | pg8000-layer |
| RabbitMQ Secret | ARMSRabbitMQCredentials |
| PostgreSQL Secret | ARMSPgCredentials |
| PostgreSQL Database | arms_ar_op |
| PostgreSQL Schema | public |
| Target Table | user_details |

---

# 2. Prerequisites

Before starting the deployment, ensure the following are available:

- AWS account with permission to create VPC resources, Amazon MQ brokers, IAM roles, Lambda functions and Secrets Manager secrets.
- AWS Region selected as `us-west-2`.
- Python 3.13 installed locally.
- Pika Python package.
- pg8000 Python package.
- PostgreSQL database endpoint and credentials.
- Access to pgAdmin 4 or another PostgreSQL client.
- Required AWS networking details, including subnet IDs and VPC ID.

The PostgreSQL database must be reachable from the Lambda functions through the configured network path.

---

# 3. Create an Amazon VPC

## 3.1 Purpose of VPC

Amazon VPC provides an isolated networking environment for the AWS resources.

The RabbitMQ broker is configured as a private broker. The Lambda functions need network connectivity to the RabbitMQ broker and PostgreSQL database.

For this POC, one VPC is used for the relevant resources.

## 3.2 Steps to create VPC

1. Log in to the AWS Management Console.
2. Search for **VPC**.
3. Open the VPC Dashboard.
4. Select **Your VPCs**.
5. Click **Create VPC**.
6. Select **VPC only**.
7. Enter the following details:

| Field | Example |
|---|---|
| Name tag | arms-rabbitmq-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 CIDR | No IPv6 CIDR block |
| Tenancy | Default |

8. Click **Create VPC**.

The CIDR block is an example. If using an existing VPC, verify that its CIDR does not conflict with networks connected to the PostgreSQL database.

## 3.3 Enable DNS settings

1. Select the newly created VPC.
2. Open the **Actions** menu.
3. Select **Edit VPC settings**.
4. Enable:
   - DNS resolution
   - DNS hostnames
5. Save the changes.

DNS resolution is important because Lambda connects to Amazon MQ using its broker hostname.

## 3.4 Create subnets

Create or use appropriate subnets inside the VPC.

Recommended POC configuration:

| Subnet | Example CIDR | Availability Zone |
|---|---|---|
| Private subnet 1 | 10.0.1.0/24 | us-west-2a |
| Private subnet 2 | 10.0.2.0/24 | us-west-2b |

Steps:

1. Open VPC → Subnets.
2. Click **Create subnet**.
3. Select the VPC.
4. Enter the subnet name and IPv4 CIDR.
5. Select the Availability Zone.
6. Create the subnet.
7. Repeat for the second subnet.

Use subnets in separate Availability Zones where supported and required by the broker deployment.

The broker and Lambda functions must have compatible network connectivity.

## 3.5 Internet and AWS service connectivity

For private subnets, determine how the Lambda functions will access AWS services such as Secrets Manager.

Possible configurations include:

- NAT Gateway with suitable route tables.
- Secrets Manager VPC interface endpoint.
- Other appropriate AWS service endpoints.

If using an interface endpoint, configure its security group and enable private DNS where applicable.

Do not assume that a Lambda function in a private subnet can reach Secrets Manager without an appropriate network path.

---

# 4. Create a Security Group

## 4.1 Purpose of Security Group

A security group controls inbound and outbound network traffic.

For this POC, one shared security group is used for the RabbitMQ broker and Lambda functions, as configured in the deployment.

Security group name:

`arms-lambda-rds-sg`

## 4.2 Create the security group

1. Open VPC → Security Groups.
2. Click **Create security group**.
3. Enter:

| Field | Value |
|---|---|
| Security group name | arms-lambda-rds-sg |
| Description | RabbitMQ and Lambda connectivity |
| VPC | Select the project VPC |

4. Configure the inbound rules.
5. Configure outbound rules.
6. Click **Create security group**.

## 4.3 Inbound rules

For the shared security group, configure the necessary inbound traffic.

Example:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 5671 | Same security group |

The self-referencing rule permits resources associated with this security group to communicate with one another on TCP 5671.

If PostgreSQL is in the same VPC and uses this security group, the required PostgreSQL inbound port must also be allowed from the Lambda security group.

For a PostgreSQL endpoint using the standard port:

| Type | Protocol | Port | Source |
|---|---|---|---|
| PostgreSQL | TCP | 5432 | Lambda security group |

If PostgreSQL is outside this VPC, configure the appropriate network path and firewall rules on the database side instead.

## 4.4 Outbound rules

The default outbound rule permits all outbound traffic.

For this POC, outbound connectivity must permit:

| Destination | Protocol | Port |
|---|---|---|
| RabbitMQ broker | TCP | 5671 |
| PostgreSQL endpoint | TCP | Configured PostgreSQL port |
| Secrets Manager | TCP | 443 |

Restrict the rules further when implementing production security controls.

## 4.5 Attach security group

Use the same security group for:

- Amazon MQ RabbitMQ broker.
- Producer Lambda.
- Consumer Lambda.
- PostgreSQL, only if it is hosted in the same VPC and the deployment design calls for this.

Important: Attaching a security group to both Lambda and the broker does not automatically create connectivity. The relevant inbound and outbound rules must still permit the required traffic.

---

# 5. Create Amazon MQ RabbitMQ Broker

## 5.1 Purpose of Amazon MQ

Amazon MQ is a managed message broker service.

RabbitMQ receives messages from the Producer Lambda and stores them in a queue. The Consumer Lambda receives messages through the AWS Lambda event source mapping.

## 5.2 Create the broker

1. Open the AWS Management Console.
2. Search for **Amazon MQ**.
3. Open Amazon MQ.
4. Select **Brokers**.
5. Click **Create broker**.
6. Select the RabbitMQ engine.

## 5.3 Broker configuration

Enter the following example configuration:

| Field | Value |
|---|---|
| Broker engine | RabbitMQ |
| Broker name | evbv_mq |
| Deployment mode | Single-instance, if suitable for the POC |
| Broker instance type | Select an available suitable instance |
| Username | Configure RabbitMQ username |
| Password | Configure a strong password |
| Public accessibility | No |
| VPC | Select the project VPC |
| Subnets | Select supported private subnets |
| Security group | arms-lambda-rds-sg |

Choose the broker deployment mode and instance type based on availability, cost and reliability requirements.

7. Review the configuration.
8. Click **Create broker**.

Wait until the broker status becomes `Running`.

## 5.4 Retrieve RabbitMQ endpoints

1. Open Amazon MQ.
2. Select the broker `evbv_mq`.
3. Locate the connection details.
4. Copy the AMQPS endpoint.

The endpoint uses port 5671.

Example hostname:

`b-xxxxxxxx-xxxx.mq.us-west-2.amazonaws.com`

Store only the hostname in the Producer Lambda's `MQ_HOST` environment variable.

Do not include:

- `amqps://`
- `:5671`

The Pika connection code supplies the protocol and port separately.

## 5.5 Access RabbitMQ Management Console

Use the broker's RabbitMQ management console endpoint.

Open it using the configured management endpoint and authenticate with the RabbitMQ username and password.

Because the broker is private, access must originate from an appropriate network that can reach the broker.

For this POC, the management console can be used to:

- Verify broker availability.
- Create queues.
- Publish test messages.
- Inspect queued messages.
- View consumer activity.

---

# 6. Create RabbitMQ Queue

The queue name used in this POC is:

`UserQueue`

## 6.1 Create queue using RabbitMQ Management Console

1. Open the RabbitMQ Management Console.
2. Log in.
3. Select the **Queues and Streams** tab.
4. Click **Add a new queue**.
5. Enter:

| Field | Value |
|---|---|
| Name | UserQueue |
| Type | Classic queue, if selected for this POC |
| Durable | Enabled |
| Auto-delete | Disabled |

6. Click **Add queue**.

The queue is now available to receive messages.

The Producer Lambda also declares the queue as durable before publishing.

Important: The queue type selected in the RabbitMQ Management Console must be compatible with the producer's queue declaration.

---

# 7. Create AWS Secrets Manager Secrets

Secrets Manager stores sensitive credentials used by the Lambda functions.

Two secrets are required.

## 7.1 Create RabbitMQ secret

1. Search for **AWS Secrets Manager**.
2. Open Secrets Manager.
3. Click **Store a new secret**.
4. Select **Other type of secret**.
5. Enter the RabbitMQ credentials as key-value pairs.

Example:

```json
{
  "username": "your-rabbitmq-username",
  "password": "your-rabbitmq-password"
}
```

6. Click Next.
7. Enter the secret name:

`ARMSRabbitMQCredentials`

8. Complete the remaining steps.
9. Click **Store**.

The Producer Lambda retrieves this secret when establishing a RabbitMQ connection.

## 7.2 Create PostgreSQL secret

1. Click **Store a new secret**.
2. Select **Other type of secret**.
3. Enter:

```json
{
  "pg_host": "your-postgresql-host",
  "pg_port": "5432",
  "pg_user": "your-database-user",
  "pg_password": "your-database-password"
}
```

4. Click Next.
5. Enter the secret name:

`ARMSPgCredentials`

6. Complete the remaining steps.
7. Click **Store**.

The Consumer Lambda retrieves this secret when connecting to PostgreSQL.

Replace the example values with the actual PostgreSQL connection details.

---

# 8. Create IAM Roles

IAM roles provide AWS service permissions to Lambda functions.

Separate execution roles are recommended for the Producer and Consumer.

## 8.1 Producer Lambda IAM role

1. Open IAM.
2. Select Roles.
3. Click Create role.
4. Select AWS service.
5. Select Lambda.
6. Continue to permissions.
7. Attach the following managed policy:

`AWSLambdaVPCAccessExecutionRole`

8. Create the role.

Add a custom policy permitting access to the RabbitMQ secret.

Example:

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

Role name example:

`rabbitM-producer-role`

## 8.2 Consumer Lambda IAM role

Create another IAM role using the Lambda trusted entity.

Attach:

`AWSLambdaVPCAccessExecutionRole`

Add permission to retrieve the PostgreSQL secret.

Example:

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

Role name example:

`rabbitM-consumer-role`

The Consumer role must also have the permissions required for the Amazon MQ Lambda event source mapping, including the applicable broker authentication and event source management permissions.

Use the AWS Lambda Amazon MQ event source mapping documentation to configure these permissions for the selected authentication method.

If the secrets use a customer-managed KMS key, grant the necessary KMS decrypt permissions.

---

# 9. Create Pika Lambda Layer

Pika is the Python library used by the Producer Lambda to communicate with RabbitMQ.

## 9.1 Create a local folder

Open Windows PowerShell.

```powershell
mkdir pika-layer
cd pika-layer
mkdir python
```

## 9.2 Install Pika

```powershell
python -m pip install pika -t python/
```

## 9.3 Create ZIP file

Navigate to the parent folder:

```powershell
cd ..
```

Create the ZIP file:

```powershell
Compress-Archive -Path .\pika-layer\python -DestinationPath .\pika-layer.zip -Force
```

## 9.4 Create Lambda Layer

1. Open AWS Lambda.
2. Select Layers.
3. Click Create layer.
4. Enter:

| Field | Value |
|---|---|
| Name | pika-layer |
| ZIP file | pika-layer.zip |
| Runtime | Python 3.13 |
| Architecture | x86_64 |

5. Click Create.

---

# 10. Create pg8000 Lambda Layer

pg8000 is the PostgreSQL Python driver used by the Consumer Lambda.

## 10.1 Create local folder

Open PowerShell:

```powershell
mkdir pg8000-layer
cd pg8000-layer
mkdir python
```

## 10.2 Install pg8000

```powershell
python -m pip install pg8000 -t python/
```

## 10.3 Create ZIP file

```powershell
cd ..
```

```powershell
Compress-Archive -Path .\pg8000-layer\python -DestinationPath .\pg8000-layer.zip -Force
```

## 10.4 Create Lambda Layer

1. Open AWS Lambda.
2. Select Layers.
3. Click Create layer.
4. Enter:

| Field | Value |
|---|---|
| Name | pg8000-layer |
| ZIP file | pg8000-layer.zip |
| Runtime | Python 3.13 |
| Architecture | x86_64 |

5. Click Create.

Ensure that the ZIP files contain a top-level `python/` directory and that the layer runtime and architecture match the Lambda function.

---

# 11. Create Producer Lambda Function

## 11.1 Purpose

The Producer Lambda receives JSON messages, validates the six required fields, retrieves RabbitMQ credentials and publishes messages to the `UserQueue`.

## 11.2 Create Lambda function

1. Open AWS Lambda.
2. Click Create function.
3. Select Author from scratch.
4. Enter:

| Field | Value |
|---|---|
| Function name | rabbitM-producer |
| Runtime | Python 3.13 |
| Architecture | x86_64 |
| Execution role | rabbitM-producer-role |

5. Click Create function.

## 11.3 Configure VPC

1. Open the Producer Lambda.
2. Go to Configuration.
3. Select VPC.
4. Click Edit.
5. Select the project VPC.
6. Select the appropriate private subnets.
7. Select `arms-lambda-rds-sg`.
8. Save.

Ensure the Lambda has a valid network path to both Amazon MQ and Secrets Manager.

## 11.4 Attach Pika layer

1. Open the Lambda function.
2. Scroll to Layers.
3. Click Add a layer.
4. Select Custom layers.
5. Select `pika-layer`.
6. Select the latest version.
7. Click Add.

## 11.5 Configure environment variables

Open Configuration → Environment variables.

Add:

| Key | Value |
|---|---|
| MQ_HOST | RabbitMQ broker hostname |
| MQ_SECRET_NAME | ARMSRabbitMQCredentials |
| MQ_QUEUE_NAME | UserQueue |

Do not include the `amqps://` prefix or port in `MQ_HOST`.

## 11.6 Add Producer Lambda code

Open the Code tab.

Add the Producer Lambda Python source file.

The code should:

1. Validate the incoming JSON message.
2. Retrieve RabbitMQ credentials from Secrets Manager.
3. Establish the TLS connection using Pika.
4. Declare the durable queue.
5. Enable publisher confirmation.
6. Publish the JSON message.
7. Close the RabbitMQ connection.

Click Deploy after saving the code.

---

# 12. Create Consumer Lambda Function

## 12.1 Purpose

The Consumer Lambda receives RabbitMQ messages through the event source mapping and performs the required PostgreSQL operations.

## 12.2 Create Lambda function

1. Open AWS Lambda.
2. Click Create function.
3. Select Author from scratch.
4. Enter:

| Field | Value |
|---|---|
| Function name | rabbitM-to-RDS |
| Runtime | Python 3.13 |
| Architecture | x86_64 |
| Execution role | rabbitM-consumer-role |

5. Click Create function.

## 12.3 Configure VPC

1. Open Configuration → VPC.
2. Click Edit.
3. Select the same project VPC.
4. Select the appropriate private subnets.
5. Select `arms-lambda-rds-sg`.
6. Save.

The Consumer Lambda needs network connectivity to PostgreSQL and Secrets Manager.

## 12.4 Attach pg8000 layer

1. Open the Layers section.
2. Click Add a layer.
3. Select Custom layers.
4. Select `pg8000-layer`.
5. Select the latest version.
6. Click Add.

## 12.5 Add Consumer Lambda code

Open the Code tab.

Add the Consumer Lambda Python source.

The code should:

1. Read `rmqMessagesByQueue` from the Lambda event.
2. Decode the Base64 message.
3. Validate the message.
4. Retrieve PostgreSQL credentials.
5. Connect to PostgreSQL using pg8000.
6. Check the message ID in `processed_messages`.
7. Execute INSERT, UPDATE or DELETE.
8. Commit successful transactions.
9. Roll back failed transactions.

Click Deploy.

---

# 13. Create PostgreSQL Tables

Connect to the PostgreSQL database using pgAdmin 4.

Database:

`arms_ar_op`

Open the Query Tool.

## 13.1 Create user_details table

```sql
CREATE TABLE IF NOT EXISTS public.user_details (
    user_id integer PRIMARY KEY,
    user_name varchar
);
```

## 13.2 Create processed_messages table

```sql
CREATE TABLE IF NOT EXISTS public.processed_messages (
    message_id varchar(100) PRIMARY KEY,
    processed_at timestamp without time zone DEFAULT NOW()
);
```

## 13.3 Verify table creation

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name IN (
      'user_details',
      'processed_messages'
  );
```

Both tables must exist before testing the Consumer Lambda.

---

# 14. Configure RabbitMQ Lambda Event Source Mapping

## 14.1 Purpose

The event source mapping connects the RabbitMQ queue to the Consumer Lambda.

It allows AWS Lambda to retrieve messages from RabbitMQ and invoke the Consumer Lambda automatically.

The Consumer Lambda does not need to establish its own Pika connection.

## 14.2 Create event source mapping

1. Open AWS Lambda.
2. Select the `rabbitM-to-RDS` function.
3. Open the Function overview.
4. Click Add trigger.
5. Select Amazon MQ.
6. Select the RabbitMQ broker.
7. Configure the following details:

| Field | Value |
|---|---|
| Broker | evbv_mq |
| Queue name | UserQueue |
| Batch size | Select an appropriate value |
| Authentication | BASIC_AUTH |
| Secret | RabbitMQ authentication secret |
| Virtual host | /, if the configuration requests it |

8. Review the networking and authentication configuration.
9. Click Add.

The exact fields displayed may depend on the AWS Console workflow and event source mapping configuration.

Wait until the event source mapping is enabled and active.

## 14.3 How it works

```text
RabbitMQ UserQueue
        |
        |
        v
AWS Lambda Event Source Mapping
        |
        |
        v
Consumer Lambda
        |
        |
        v
PostgreSQL
```

The Lambda service manages message polling and delivery acknowledgements.

Do not implement manual RabbitMQ `basic_ack()` calls inside this Lambda event handler.

---

# 15. Test Producer Lambda

## 15.1 Create a test event

Open `rabbitM-producer`.

Go to the Test tab.

Create a test event with the following JSON:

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

Click Test.

Expected result:

```json
{
  "status": "success",
  "message": "Message published successfully",
  "queue": "UserQueue"
}
```

The actual Lambda response also includes the published data.

## 15.2 Verify RabbitMQ

Open the RabbitMQ Management Console.

1. Select Queues and Streams.
2. Select `UserQueue`.
3. Check the message count and consumer information.

If the Consumer Lambda is already active, the message may be consumed quickly and may not remain visible in the ready-message count.

---

# 16. Test Consumer Lambda and PostgreSQL

After publishing the message, verify the Consumer Lambda execution.

## 16.1 Check CloudWatch Logs

1. Open AWS Lambda.
2. Select `rabbitM-to-RDS`.
3. Open Monitor.
4. Click View CloudWatch logs.
5. Open the latest log stream.

Look for messages indicating:

- Consumer started.
- PostgreSQL connection established.
- Message received.
- Operation successful.
- Processing completed.

## 16.2 Verify PostgreSQL records

Open pgAdmin 4.

Execute:

```sql
SELECT *
FROM public.user_details;
```

Verify that the new record exists.

Then execute:

```sql
SELECT *
FROM public.processed_messages;
```

Verify that the message ID has been registered.

---

# 17. Test CRUD Operations

The POC supports INSERT, UPDATE and DELETE.

## 17.1 INSERT

```json
{
  "message_id": "MSG-INSERT-001",
  "message_desc": "INSERT",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay"
  }
}
```

Expected result: a new record is inserted.

## 17.2 UPDATE

```json
{
  "message_id": "MSG-UPDATE-001",
  "message_desc": "UPDATE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001,
    "user_name": "Vinay Kumar"
  }
}
```

Expected result: the existing record is updated.

## 17.3 DELETE

```json
{
  "message_id": "MSG-DELETE-001",
  "message_desc": "DELETE",
  "database_name": "arms_ar_op",
  "schema_name": "public",
  "table_name": "user_details",
  "columns": {
    "user_id": 4001
  }
}
```

Expected result: the record is deleted.

---

# 18. Failure Handling

The following failure cases should be considered.

| Failure | Possible reason | Recommended action |
|---|---|---|
| Producer connection failure | Incorrect hostname or network rules | Verify broker endpoint and security group |
| RabbitMQ authentication failure | Invalid username or password | Check Secrets Manager |
| TLS connection failure | TLS or certificate configuration | Verify AMQPS configuration |
| Consumer not invoked | Event source mapping issue | Check mapping status and logs |
| PostgreSQL connection failure | Invalid endpoint or network rules | Verify secret and database connectivity |
| INSERT failure | Duplicate primary key | Check existing record |
| UPDATE failure | Record does not exist | Verify primary key |
| DELETE failure | Record does not exist | Verify primary key |
| Duplicate message | Message redelivery | Check processed_messages |
| Secrets Manager access failure | IAM or networking issue | Verify IAM and service endpoint connectivity |

## 18.1 Transaction handling

Successful processing:

```python
connection.commit()
```

Failed processing:

```python
connection.rollback()
```

The database operation and message ID registration are committed together.

## 18.2 Message acknowledgement

The Lambda event source mapping handles RabbitMQ acknowledgements.

If a Lambda invocation fails, the event source mapping may retry or redeliver the message according to its configured behavior.

The `processed_messages` table provides application-level duplicate protection for messages whose earlier processing transaction committed successfully.

For production deployments, configure and test retry limits, dead-letter handling, and failure isolation.

---

# 19. Monitoring

Use Amazon CloudWatch to monitor the Lambda functions.

### Producer Lambda monitoring

Check:

- Invocation count.
- Error count.
- Duration.
- RabbitMQ connection failures.
- Message publishing failures.

### Consumer Lambda monitoring

Check:

- Invocation count.
- Error count.
- Duration.
- PostgreSQL connection failures.
- Message processing failures.
- Duplicate message logs.

### RabbitMQ monitoring

Use RabbitMQ Management Console to inspect:

- Queue status.
- Ready messages.
- Unacknowledged messages.
- Consumer count.
- Connection count.
- Message publishing and delivery rates.

---

# 20. Final Deployment Checklist

## Infrastructure

- [ ] AWS Region selected as us-west-2.
- [ ] VPC created or existing VPC selected.
- [ ] DNS resolution enabled.
- [ ] Private subnets created or selected.
- [ ] Security group created.
- [ ] Security group rules configured.
- [ ] Required network connectivity verified.

## Amazon MQ

- [ ] RabbitMQ broker created.
- [ ] Broker status is Running.
- [ ] Broker configured as private.
- [ ] RabbitMQ credentials created.
- [ ] Broker hostname retrieved.
- [ ] RabbitMQ Management Console accessible.
- [ ] UserQueue created.

## Secrets Manager and IAM

- [ ] ARMSRabbitMQCredentials created.
- [ ] ARMSPgCredentials created.
- [ ] Producer IAM role created.
- [ ] Consumer IAM role created.
- [ ] Secrets Manager permissions configured.
- [ ] VPC execution permissions configured.
- [ ] Event source mapping permissions configured.

## Lambda

- [ ] Pika layer created.
- [ ] pg8000 layer created.
- [ ] Producer Lambda created.
- [ ] Consumer Lambda created.
- [ ] VPC configurations completed.
- [ ] Security group attached.
- [ ] Environment variables configured.
- [ ] Lambda code deployed.

## PostgreSQL

- [ ] Database arms_ar_op available.
- [ ] user_details table created.
- [ ] processed_messages table created.
- [ ] Primary keys verified.
- [ ] PostgreSQL connectivity tested.

## Event Source Mapping

- [ ] Amazon MQ trigger created.
- [ ] RabbitMQ broker selected.
- [ ] UserQueue selected.
- [ ] Authentication configured.
- [ ] Event source mapping enabled.
- [ ] Consumer invocation verified.

## Testing

- [ ] Producer connection tested.
- [ ] RabbitMQ publish tested.
- [ ] Consumer invocation tested.
- [ ] PostgreSQL connection tested.
- [ ] INSERT tested.
- [ ] UPDATE tested.
- [ ] DELETE tested.
- [ ] Duplicate message tested.
- [ ] CloudWatch logs reviewed.

---

# 21. Conclusion

This deployment establishes an asynchronous integration between RabbitMQ and PostgreSQL using AWS Lambda.

The Producer Lambda publishes JSON messages to the RabbitMQ queue through Pika over TLS.

The AWS Lambda event source mapping retrieves messages from RabbitMQ and invokes the Consumer Lambda.

The Consumer Lambda uses pg8000 to execute database operations in PostgreSQL.

AWS Secrets Manager stores the credentials, IAM controls service permissions, and VPC networking provides the required private connectivity.

The architecture separates message publishing and database processing, allowing the POC to be extended with additional consumers, tables, database operations, retries and monitoring.

**Deployment result:** RabbitMQ messages can be published through the Producer Lambda, consumed by the Consumer Lambda, and applied to PostgreSQL using the INSERT, UPDATE and DELETE operations.