Reference: 
* [1] https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-java-message-service-jms-client.html
* [2] https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-jms-code-examples.html
* [3] https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/examples-sqs-messages.html
* [4] https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-jms-code-examples.html
* [5] https://aws.amazon.com/getting-started/hands-on/filter-messages-published-to-topics/
* [6] https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-simple-notification-service.html
* [7] https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html

# Send message to SQS

Library to use: **aws-java-sdk-sqs** , can be found at https://mvnrepository.com/artifact/com.amazonaws/aws-java-sdk-sqs

To connect to sqs, use

`final AmazonSQS sqs = AmazonSQSClientBuilder.defaultClient();`

If windows already install [AWS CLI](https://aws.amazon.com/cli/) with credentials setup, AWS can get the credentials from there

or
```
final AmazonSQS sqs = AmazonSQSClientBuilder.standard()
		        .withRegion(Region.getRegion(Regions.US_EAST_2).getName())
		        .withCredentials(DefaultAWSCredentialsProviderChain.getInstance()).build();
// choose your region and credentials DefaultAWSCredentialsProviderChain.getInstance() by default gets credentials from AWS CLI
```
To get list of queues
`ListQueuesResult listQueues = sqs.listQueues();`

Follow [3] to send a message
```
        SendMessageRequest send_msg_request = new SendMessageRequest()
                .withQueueUrl(queueUrl)
                .withMessageBody("hello world")
                .withDelaySeconds(5);
        sqs.sendMessage(send_msg_request);
```

To check SQS message on AWS, go to Amazon SQS > select the queue to check > Send and receive message

![image](https://user-images.githubusercontent.com/37680968/138239054-dab8e7cf-beed-473d-8c2e-08107a612406.png)

Click to Poll for messages to get the message

![image](https://user-images.githubusercontent.com/37680968/138239272-8a2a8c5d-3c7b-4934-8188-4e401c45b617.png)

Select the message to check and View details

![image](https://user-images.githubusercontent.com/37680968/138239771-59ef1464-5783-4c6c-8585-b3ef149d9b81.png)

Steps

1. Create SQS

2. Create SNS topic with subscribed SQS, SQS subscribe to the topic

3. Use filter **Subscription filter policy** of SNS to filter to correct SQS

Sample filter
```
{
  "order_status": [
    "accepted"
  ]
}
```
## To write file to S3

Reference:
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/uploading-downloading-objects.html

## Update a file to S3
* https://stackoverflow.com/questions/33106248/updating-a-file-in-amazon-s3-bucket/33106542

## Read a file from S3
* https://stackoverflow.com/questions/28568635/read-aws-s3-file-to-java-code

### For easy getting a property from Json:

```
<dependency>
    <groupId>org.json</groupId>
    <artifactId>json</artifactId>
    <version>20210307</version>
</dependency>
```
Code sample
```
JSONObject jsonObject = new JSONObject(jsonString);
String timeStamp = jsonObject.getString("Timestamp")
```
To create event to notify when the files change:

Select bucket > Properties > Create event notification

Problem may have when create notification

![image](https://user-images.githubusercontent.com/37680968/138993287-868e23cb-6a1b-4c92-9c8d-03b63ff4bb60.png)

Notice that Amazon has a warning

![image](https://user-images.githubusercontent.com/37680968/138993577-4f93d95d-5edc-4e0c-9867-9470d74960d6.png)

Reference: https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html

To add config, refer: 
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/ways-to-add-notification-config-to-bucket.html
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html

Go to SQS > Select queue > Policies > Add more config to the current policy
```
"Condition": {
      "ArnLike": { "aws:SourceArn": "arn:aws:s3:*:*:awsexamplebucket1" },
      "StringEquals": { "aws:SourceAccount": "bucket-owner-account-id" }
   }
```
and notice this part as well, please refer to Amazon documentation: https://docs.aws.amazon.com/AmazonS3/latest/userguide/ways-to-add-notification-config-to-bucket.html#step2-enable-notification

```
"Principal": {
    "Service": "s3.amazonaws.com"  
   },
```

To customize the event message, read: https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html

To avoid showing full ARN (including id, etc.), can get it by code. Refer to: 
* https://stackoverflow.com/questions/36721014/aws-sns-how-to-get-topic-arn-by-topic-name 
* https://stackoverflow.com/questions/36487577/aws-sns-get-topic-by-name/38088028#38088028

we can call the `create` method, if the topic exists, it return the existing one. We can try something like this to get the topic arn.

```
    private String getSnsTopicArnByTopicName(String topicName) throws AmazonSNSException {
        CreateTopicRequest request = new CreateTopicRequest(topicName);
        CreateTopicResult result = snsClient.createTopic(request);
        return result.getTopicArn();
    }
```
