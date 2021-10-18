Reference: 
* https://www.youtube.com/watch?v=j88icq7JArI
* https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.DynamoDB.html
* https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TaskSettings.ErrorHandling.html

Steps to do:

1. create IAM Policy

To check AWS ID: https://docs.aws.amazon.com/IAM/latest/UserGuide/console_account-alias.html#FindingYourAWSId

* Follow https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.DynamoDB.html to add policy

2. create IAM Role

* Select your use case

![image](https://user-images.githubusercontent.com/37680968/137634047-c0ef26e4-fab6-43b4-b8de-f50c78653f68.png)

![image](https://user-images.githubusercontent.com/37680968/137633766-195ff821-6cbb-477f-9d5f-24e30e8f9dc8.png)

3. Create Rule to migrate

4. Create DMS instance
* Create source: from Postgres
* Create target: target DynamoDb
** input service role created in step 2

5. Test DMS connection

![image](https://user-images.githubusercontent.com/37680968/137637381-e3cce87f-ca77-49ec-b9c4-fea3cdf1dc22.png)

![image](https://user-images.githubusercontent.com/37680968/137637399-6472daa8-c066-425c-b413-37a94cc3d2d1.png)

6. Create Task in DMS to migrate

![image](https://user-images.githubusercontent.com/37680968/137637457-bab4bb2c-ec52-475a-8e48-1ef733f18df0.png)

Table mapping 

```
{
	"rules": [
		{
			"rule-type": "selection",
			"rule-id": "1",
			"rule-name": "1",
			"object-locator": {
				"schema-name": "public",
				"table-name": "user_info"
			},
			"rule-action": "include"
		},
		{
			"rule-type": "selection",
			"rule-id": "2",
			"rule-name": "2",
			"object-locator": {
				"schema-name": "public",
				"table-name": "subscription"
			},
			"rule-action": "include"
		},
		{
			"rule-type": "object-mapping",
			"rule-id": "3",
			"rule-name": "MapTblUser",
			"rule-action": "map-record-to-record",
			"object-locator": {
				"schema-name": "public",
				"table-name": "user_info"
			},
			"target-table-name": "user_info_t",
			"mapping-parameters": {
				"partition-key-name": "UserName",
				"exclude-columns": [
					"id",
					"name",
					"surname",
					"birthday"
				],
				"attribute-mappings": [					
					{
						"target-attribute-name": "UserName",
						"attribute-type": "scalar",
						"attribute-sub-type": "string",
						"value": "${name}, ${surname}"
					},
					{
						"target-attribute-name": "DoB",
						"attribute-type": "scalar",
						"attribute-sub-type": "string",
						"value": "${birthday}"
					}
				]
			}
		},
		{
			"rule-type": "object-mapping",
			"rule-id": "4",
			"rule-name": "MapTblUserSubs",
			"rule-action": "map-record-to-record",
			"object-locator": {
				"schema-name": "public",
				"table-name": "subscription"
			},
			"target-table-name": "subscription_t",
			"mapping-parameters": {
				"partition-key-name": "SubscriptionInfo",
				"exclude-columns": [
					"id",
					"user_id",
					"start_date"
				],
				"attribute-mappings": [					
					{
						"target-attribute-name": "SubscriptionInfo",
						"attribute-type": "scalar",
						"attribute-sub-type": "string",
						"value": "${user_id}, ${start_date}"
					}
				]
			}
		}
	]
}
```

Source:

![image](https://user-images.githubusercontent.com/37680968/137639037-02b4617f-ebb9-40b6-b5bc-469ed57a49eb.png)

I am having error on table user and I think "user" is a special word in postgres, check on google: **postgres reserved words**, migration might cause an error 

![image](https://user-images.githubusercontent.com/37680968/137660970-045b52d9-16b2-46d0-a314-a17f74597119.png)

I use a workaround by renaming the table "user" to something else

![image](https://user-images.githubusercontent.com/37680968/137661052-9d313536-8b4a-4177-bec2-4404182dcfdf.png)

But still got error. I need to find another way.

Result:

TO BE UPDATED...

To analyze in case of error, need to turn on cloud watch: https://aws.amazon.com/premiumsupport/knowledge-center/dms-task-error-status/

# Notes:

If cannot login putty, remember to check security group, because with dynamic IP, when the admin choose <my IP>, it may cause connection time out: https://stackoverflow.com/questions/33125410/unable-to-connect-to-amazon-ec2-instance-via-putty
