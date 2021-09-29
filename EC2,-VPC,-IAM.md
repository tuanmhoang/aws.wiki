# 1. Setup services
## 1.1 Setup EC2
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

![ec2_8](https://user-images.githubusercontent.com/37680968/135201434-aee290c8-aaa3-4e4c-a575-4eb400071023.PNG)

=> Notice that the message **putty key format to new**. To  fix this, check https://superuser.com/questions/1647896/putty-key-format-too-new-when-using-ppk-file-for-putty-ssh-key-authentication and it should fix the problem

![ec2_9](https://user-images.githubusercontent.com/37680968/135201657-c525571a-8c28-434f-a539-8bd032b20eec.PNG)

## 1.2 Setup user to connect to EC2

Reference: https://aws.amazon.com/premiumsupport/knowledge-center/new-user-accounts-linux-instance/

Steps to do:
1. Generate key pair
1. Import key pair on aws console
1. Create new user on EC2. Example: ec2admin
1. Add the key to that newly created user
1. Use putty to connect

![user_4](https://user-images.githubusercontent.com/37680968/135298898-16163aa6-c3d3-4da3-952d-e3715b73aa4a.PNG)

# Notes
Remember to turn off/stop EC2 instance when not use to save money if use for studying purpose
