# Deployment notes

## Resources
- Region: `us-west-2`
- Broker: `evbv_mq`
- Queue: `UserQueue`
- Producer: `rabbitM-producer`
- Consumer: `rabbitM-to-RDS`
- Database: `arms_ar_op`

## Secrets
- `ARMSRabbitMQCredentials`: JSON keys `username`, `password`.
- `ARMSPgCredentials`: keys `pg_host`, `pg_port`, `pg_user`, `pg_password`.

Never commit secret values.

## Producer environment
- `MQ_HOST`: broker hostname only, without `amqps://` or `:5671`.
- `MQ_SECRET_NAME`: `ARMSRabbitMQCredentials`.
- `MQ_QUEUE_NAME`: `UserQueue`.

The producer uses TLS port `5671` and virtual host `/`. Ensure network access to the private broker and permission to read the secret.

## Consumer
The consumer uses Python 3.13 and `pg8000`; it reads PostgreSQL credentials from Secrets Manager. Ensure VPC connectivity to PostgreSQL and permission to read the secret. Configure the Amazon MQ RabbitMQ event source mapping for `UserQueue`.

## Database
Create/verify `public.user_details` and `public.processed_messages` using the SQL in the root README.

## Source control
Copy the exact deployed code from the Lambda console into `lambda/producer/lambda_function.py` and `lambda/consumer/lambda_function.py`. Those source files are placeholders until populated. Do not commit secrets, endpoints, or account-specific identifiers.
