---
title: AWS SDK for Ruby Cheat Sheet
tags:
  - CheatSheet
---
## Setup

**Install Ruby and the gems**
```bash
sudo pacman -S ruby ruby-stdlib
gem install aws-sdk-s3 aws-sdk-sqs
```

The clients read the region and the credentials from your AWS configuration or from the environment. Each IAM policy here allows only what its code does. Replace the region, the account ID `123456789012`, and the names.

## S3

### Get an Object

```ruby
require "aws-sdk-s3"

s3 = Aws::S3::Client.new

s3.get_object(
  bucket: "my-bucket",
  key: "report.csv",
  response_target: "report.csv", # local file
)
```

**IAM policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

An object ARN ends with `/*` or with a key. The ARN of the bucket itself, `arn:aws:s3:::my-bucket`, is for bucket actions such as `s3:ListBucket`.

### Put an Object

```ruby
require "aws-sdk-s3"

s3 = Aws::S3::Client.new

File.open("report.csv", "rb") do |file|
  s3.put_object(bucket: "my-bucket", key: "report.csv", body: file)
end
```

**IAM policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

## SQS

### Consumer

```ruby
require "aws-sdk-sqs"

sqs = Aws::SQS::Client.new
queue_url = "https://sqs.us-east-1.amazonaws.com/123456789012/my-queue"

response = sqs.receive_message(
  queue_url: queue_url,
  max_number_of_messages: 10,
  wait_time_seconds: 20,
)

response.messages.each do |message|
  puts "Received message: #{message.body}"
  sqs.delete_message(queue_url: queue_url, receipt_handle: message.receipt_handle)
end
```

- `wait_time_seconds` above 0 is long polling: the call waits for a message. The maximum is 20.
- `max_number_of_messages` is from 1 to 10.
- Delete each message after you process it. If you do not, the queue delivers it again.

**IAM policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage"],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:my-queue"
    }
  ]
}
```

### Producer

**Standard queue**
```ruby
require "aws-sdk-sqs"

sqs = Aws::SQS::Client.new

sqs.send_message(
  queue_url: "https://sqs.us-east-1.amazonaws.com/123456789012/my-queue",
  message_body: "Hello",
)
```

**FIFO queue** (the name ends with `.fifo`)
```ruby
require "aws-sdk-sqs"

sqs = Aws::SQS::Client.new

sqs.send_message(
  queue_url: "https://sqs.us-east-1.amazonaws.com/123456789012/my-queue.fifo",
  message_body: "Hello",
  message_group_id: "order-42",
  message_deduplication_id: "order-42-created",
)
```

| Parameter                  | Standard queue                                | FIFO queue                                                                 |
|:-------------------------- |:--------------------------------------------- |:-------------------------------------------------------------------------- |
| `message_group_id`         | Optional, for fair queues. It gives no order. | Required. Messages of one group stay in order.                             |
| `message_deduplication_id` | Do not set it. It is for FIFO queues only.    | Required, unless the queue has content-based deduplication                 |
| `delay_seconds`            | 0 to 900                                      | Not allowed per message. Set the delay on the queue.                       |

Each of the two IDs has a maximum of 128 characters.

**IAM policy** (for a FIFO queue, end the ARN with `.fifo`)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-1:123456789012:my-queue"
    }
  ]
}
```
