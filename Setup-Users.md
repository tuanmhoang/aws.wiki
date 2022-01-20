## 1. Setup Policy
Can create custom Policy or use existing ones

## 2. Create User groups
Click Create Group > Name of group > Attach Policies > Create Group

## 3. Create user and assign to group

Go to IAM > Add user > Next > In **Add user to group** select the group > Next > Next > Create User

After creating user, the user can login with the given URL by Amazon.

Once user created, go to Security Credentials tab to create access key. More details: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html

![user_3](https://user-images.githubusercontent.com/37680968/135229606-44fc7817-1259-4e14-892a-2a3942def7d6.PNG)

**Notes**

Should create IAM user with AdministratorAccess instead of using admin user.

![user_2](https://user-images.githubusercontent.com/37680968/135228370-d62269e9-02cd-42ba-9c72-be6fe5853e57.PNG)

## 4. Change user in AWS CLI

https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html

Can go to `config ` and `credentials` file then try to switch profile by using `export AWS_PROFILE=<selected user>`

To get MFA: https://aws.amazon.com/premiumsupport/knowledge-center/authenticate-mfa-cli/

Try `aws sts get-session-token --serial-number arn-of-the-mfa-device --token-code code-from-token`