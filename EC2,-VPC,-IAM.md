# 1. Setup services
## 1. Setup EC2
### 1.1 EC2 

Choose Launch Instance

![ec2_1](https://user-images.githubusercontent.com/37680968/135194186-9a81eec8-ab4f-4449-89b6-82074c3379b8.png)

Select the type that we want

![ec2_2](https://user-images.githubusercontent.com/37680968/135196665-be4d1b41-99b7-46f0-bda6-daf0d5922597.PNG)

Choose Review and launch

![ec2_3](https://user-images.githubusercontent.com/37680968/135196778-8639ba40-4804-42bd-b314-738b5dd0da65.PNG)

Click to Launch

![ec2_4](https://user-images.githubusercontent.com/37680968/135197039-2881afab-b533-495b-b4de-8b10a8cdef0c.PNG)

Create key pair > Download key pair > Launch instances 

![ec2_5](https://user-images.githubusercontent.com/37680968/135197176-41d9a07e-93e3-4699-b959-a606cd54e09f.PNG)

Click to View instances to check the instance 

Click to Connect to know how to connect to the instance

**Notes**:
* If we lose key pair => need to generate a new one
* The easiest for Windows to connect to AWS machine is to use git 

![ec2_7](https://user-images.githubusercontent.com/37680968/135198971-cb1f44f8-56af-46b2-843c-2775c4626059.PNG)
* Reference for Windows using Putty: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html

* When you use Putty, you may have this issue

![new](https://user-images.githubusercontent.com/37680968/135820214-5a44ab7b-9477-41ac-8107-f7a5290e7a34.png)

=> Notice that the message **putty key format to new**. To  fix this, check https://superuser.com/questions/1647896/putty-key-format-too-new-when-using-ppk-file-for-putty-ssh-key-authentication and it should fix the problem

![ec2_9](https://user-images.githubusercontent.com/37680968/135201657-c525571a-8c28-434f-a539-8bd032b20eec.PNG)

### 1.2 Setup user to connect to EC2

Reference: https://aws.amazon.com/premiumsupport/knowledge-center/new-user-accounts-linux-instance/

Steps to do:
1. Generate key pair
1. Import key pair on aws console
1. Create new user on EC2. Example: ec2admin
1. Add the key to that newly created user
1. Use putty to connect

![user_4](https://user-images.githubusercontent.com/37680968/135298898-16163aa6-c3d3-4da3-952d-e3715b73aa4a.PNG)

## 2. Setup VPC

Reference: 
* https://www.youtube.com/watch?v=gUesnoDzNr4
* https://www.youtube.com/watch?v=bGDMeD6kOz0
* https://www.youtube.com/watch?v=AcrDXd8csKE
* https://stackoverflow.com/questions/51734945/cidr-address-is-not-within-cidr-address-from-vpc

Sample:

![rds_5](https://user-images.githubusercontent.com/37680968/135791442-dd63a8ae-4939-4089-875d-1ea073a8ab46.PNG)

Steps to do:
1. create vpc
2. create internet gateway
3. attach internet gateway to vpc
4. create subnets
* public subnet
* private subnet
5. create route tables
* public route tables
* private route tables
* config routes
* config subnet asociations
6. create security groups
* edit inbound rules
7. create network ACLs
* edit inbound rules
8. create EC2s
* public EC2
9. private EC2/ RDS

## 3. Springboot app

Since the purpose is to use RDS, docker can be used for local testing, run `docker compose up`

**application.yml**

```
server:
    port: ${svport}
spring:
    datasource:
        password: ${dbpassword}
        url: ${dburl}
        username: ${dbuser}
    jpa: 
        hibernate:
            hibernate:
                ddl-auto: update
            database-platform: ${dbplatform}
    liquibase:
        change-log: classpath:db/changelog/changelog-master.yml
        enabled: true
```

To run the app, 

1. Use WinSCP to copy the jar file to EC2 and run 

`java -jar jmp-service-rest-0.0.1-SNAPSHOT.jar --svport=<svport> --dbpassword=<dbpassword> --dburl=<dburl> --dbuser=<dbuser> --dbplatform=<dbplatform>`

2. Use code deploy: https://aws.amazon.com/getting-started/tutorials/deploy-code-vm/

After deploying, can use `{{baseurl}}/v1/check` to check if the service is up

For testing, can setup Postman client to test

![image](https://user-images.githubusercontent.com/37680968/136703122-3487dd1d-ce38-494f-be48-03f578e308c0.png)

And verify the result

![image](https://user-images.githubusercontent.com/37680968/136703170-4825d33f-84d1-41a8-9b56-1b7aa976121a.png)

![image](https://user-images.githubusercontent.com/37680968/136703184-1c355622-54ac-4d87-87a2-3189c725d0dc.png)

We can also use putty to connect to EC2 > login RDS to check the result.

To login to RDS from EC2: `psql --host=<host> --username=<username> --dbname=<dbname>`

And verify the result

![image](https://user-images.githubusercontent.com/37680968/136703342-51d5e445-35e5-4e0d-94ba-b92b739babc6.png)

## 4. RDS

RDS backup: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html

![image](https://user-images.githubusercontent.com/37680968/136703711-a7f8bb18-d0ee-46b9-a002-8e5e6babb9bc.png)

To get an email on RDS change, go to RDS > Event subscription

![image](https://user-images.githubusercontent.com/37680968/136705087-d7b466d8-58e5-4e15-8fbe-3dbc2b0395c4.png)

An email will send to your email to confirm subscription

![image](https://user-images.githubusercontent.com/37680968/136705453-e7672c8c-e66e-48ac-993f-d0a38d643b7f.png)

![image](https://user-images.githubusercontent.com/37680968/136705688-b349c964-ef02-4e74-b6ea-f1e112e648d2.png)

# Notes
Remember to turn off/stop EC2 instance when not use to save money if use for studying purpose

Cannot find a valid baseurl for repo: amzn2-core/2/x86_64

Reference: https://stackoverflow.com/questions/20822021/amazon-ec2-instance-cant-update-or-use-yum

![general](https://user-images.githubusercontent.com/37680968/135566897-a898dce7-994d-4f47-b3d3-b4e5927cd632.PNG)

