# Contents

- [API gateway](#api-gateway)

## API gateway

* Different between HTTP API and Rest API

https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html

### Use HTTP API to integrate with Lambda

https://docs.aws.amazon.com/apigateway/latest/developerguide/getting-started.html

### Notes

Be notice to the authorization, or lambda cannot perform action on DynamoDb

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_lambda-access-dynamodb.html

Example to config IAM policy from Amazon
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadWriteTable",
            "Effect": "Allow",
            "Action": [
                "dynamodb:BatchGetItem",
                "dynamodb:GetItem",
                "dynamodb:Query",
                "dynamodb:Scan",
                "dynamodb:BatchWriteItem",
                "dynamodb:PutItem",
                "dynamodb:UpdateItem"
            ],
            "Resource": "arn:aws:dynamodb:*:*:table/SampleTable"
        },
        {
            "Sid": "GetStreamRecords",
            "Effect": "Allow",
            "Action": "dynamodb:GetRecords",
            "Resource": "arn:aws:dynamodb:*:*:table/SampleTable/stream/* "
        },
        {
            "Sid": "WriteLogStreamsAndGroups",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CreateLogGroup",
            "Effect": "Allow",
            "Action": "logs:CreateLogGroup",
            "Resource": "*"
        }
    ]
}
```

Tips to work

1. Create lambda
2. Create API gateway
3. Test lambda
3.1 If success --> OK
3.2 If fail --> check cloud watch, could be policy or implementation, etc.
4. Integrate gateway and lambda
4.1. If success --> OK
4.2. If fail --> something wrong with gateway or implementation

Exception

```
name cannot be null: java.lang.IllegalArgumentException
java.lang.IllegalArgumentException: name cannot be null
	at com.amazonaws.util.ValidationUtils.assertNotNull(ValidationUtils.java:37)
	at com.amazonaws.services.dynamodbv2.document.ItemUtils.checkInvalidAttribute(ItemUtils.java:597)
	at com.amazonaws.services.dynamodbv2.document.internal.InternalUtils.checkInvalidAttribute(InternalUtils.java:323)
	at com.amazonaws.services.dynamodbv2.document.Item.withString(Item.java:108)
	at com.tuanhm.aws.lambda.product.service.DataService.uploadProduct(DataService.java:23)
	at com.tuanhm.aws.lambda.product.UploadProductHandler.handleRequest(UploadProductHandler.java:27)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.base/java.lang.reflect.Method.invoke(Unknown Source)
```

Refer to https://stackoverflow.com/questions/41796355/aws-error-downloading-object-from-s3-profile-file-cannot-be-null

API gateway model

```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title" : "ProductRequest",
  "type" : "object",
   "properties": {
        "id": { "type": "number" },
        "name": { "type": "string" },
        "price": { "type": "number" },
        "imgUrl": { "type": "string" }
   }
}
```
Reference: https://docs.aws.amazon.com/apigateway/latest/developerguide/models-mappings.html#models-mappings-models

Config for gateway

![image](https://user-images.githubusercontent.com/37680968/139876197-2d334ccb-20cf-4294-8eca-f01df5bcb68e.png)

![image](https://user-images.githubusercontent.com/37680968/139877409-509f1e3c-806e-476b-9672-52a2695f31ab.png)

![image](https://user-images.githubusercontent.com/37680968/139877559-5b023ae9-7ee8-433d-9a5b-6f057977800a.png)

After config, deploy API > create stage

Error

```
{
    "message": "Missing Authentication Token"
}
```

This could because the URL is incorrect, try to check https://stackoverflow.com/questions/39655048/missing-authentication-token-while-accessing-api-gateway

## DynamoDb trigger lambda

Can do this using stream. Refer:

* https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html
* https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html

Notice the Policy and Role mentioned in https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html

S3 static web hosting: https://aws.amazon.com/getting-started/projects/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/module-1/

Follow the guide, points to be noticed:

* Edit policy, make it public

> Click on Edit and uncheck:
>
> "Block new public bucket policies"
>
> "Block public and cross-account access if bucket has public policies"

* Enable web hosting: https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html

Result:

![image](https://user-images.githubusercontent.com/37680968/140299236-a8026007-0cc5-47d6-94b4-ea754e1765d8.png)

Check event triggered by Dynamodb
```
public class DynamoTriggerHandler implements RequestHandler<DynamodbEvent, String> {
    @Override
    public String handleRequest(DynamodbEvent ddbEvent, Context context) {
        LambdaLogger logger = context.getLogger();
        logger.log("getting data...");
        for (DynamodbStreamRecord record : ddbEvent.getRecords()) {
            logger.log("record.getEventID(): " + record.getEventID());
            logger.log("record.getEventName(): " + record.getEventName());
            logger.log("record.getDynamodb().toString(): " + record.getDynamodb().toString());
        }
        return "Successfully processed " + ddbEvent.getRecords().size() + " records.";
    }
}
```

Result

![image](https://user-images.githubusercontent.com/37680968/140305172-a7a0175c-fcfb-4645-b9bb-3a39ecf471a5.png)

To create/write HTML file, need to add policies for lambda for example

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Resource": "*",
            "Action": "sts:AssumeRole"
        },
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::tuanmhoangproducts/*"
        }
    ]
}
```

index.html in aws s3 displaying raw text: https://stackoverflow.com/questions/41662358/index-html-in-aws-s3-displaying-raw-text

Solution: to add metata as `text/html`

```
try(InputStream inputStream = IOUtils.toInputStream(msgToWrite, StandardCharsets.UTF_8)) {
    ObjectMetadata metadata = new ObjectMetadata();
    metadata.setContentType("text/html");
    metadata.addUserMetadata("title", "Product data");
    s3Client.putObject(BUCKET_DIR_LOCATION,
        HTML_FILE_NAME,
        inputStream,
        metadata
    );
} catch (AmazonS3Exception | IOException e) {
    logger.log(String.format("Error while get object in directory: %s with fileName: %s, with exception %s",
        BUCKET_DIR_LOCATION,
        HTML_FILE_NAME,
        e.getMessage())
    );
}
```

Amazon warns about
```
WARNING: No content length specified for stream data.  Stream contents will be buffered in memory and could result in out of memory errors.
```

Can try to add

```
metadata.setContentLength(htmlContentAsString.length());
```

Reference: https://stackoverflow.com/questions/32967067/s3-warning-no-content-length-specified-for-stream-data