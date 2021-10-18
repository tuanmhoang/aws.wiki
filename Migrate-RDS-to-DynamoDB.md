## Reference: 
* https://www.youtube.com/watch?v=j88icq7JArI
* https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Target.DynamoDB.html
* https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TaskSettings.ErrorHandling.html

## Steps to do:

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
						"value": "${id}, ${name} ${surname}"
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

But still got error. After checking the log, I found the reason

![image](https://user-images.githubusercontent.com/37680968/137674392-19b32bf2-2e6b-46b3-9017-027f7114c279.png)

I need to update the policy because I changed the table name and after changing the policy, I run the task again

![image](https://user-images.githubusercontent.com/37680968/137674621-851b2118-a06d-481a-9e7c-ddc917ffcbfb.png)

### Result:

Check DynamoDb, there are 2 migrated tables

![image](https://user-images.githubusercontent.com/37680968/137674732-c4db729d-efe3-46b1-8f8e-611a4016759e.png)

And the tables also have data

![image](https://user-images.githubusercontent.com/37680968/137674812-54f2ff78-ad7d-4a5b-b07e-18b72dd09b6e.png)

![image](https://user-images.githubusercontent.com/37680968/137674828-81b9fba4-9fb3-4548-bef4-e454df205c13.png)

# Notes:

If cannot login putty, remember to check security group, because with dynamic IP, when the admin choose <my IP>, it may cause connection time out: https://stackoverflow.com/questions/33125410/unable-to-connect-to-amazon-ec2-instance-via-putty

To analyze in case of error, need to turn on cloud watch: https://aws.amazon.com/premiumsupport/knowledge-center/dms-task-error-status/
