[Click Here](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_10)# Creating  AWS Lambda 

Team Lab Details:

**Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE**

**Claude Aloumon https://github.com/aloumon/CS5551-ASE**

### Requirements:

Create AWS User.

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html

Install aws cli.

https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

Configure aws cli.

https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html


(Optional) Create the AWS serverless backend following below steps.

https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html

## Workflow:

**Step 1:**

• First we needed to create an IAM User in our AWS Account.
And we did and here is screenshoot of user created.

![image](https://user-images.githubusercontent.com/60244009/79035798-60058f80-7b87-11ea-9ae1-49dfc8b14a75.png)

**Step 2:**

• Installing AWS CLI is needed for completing the lab 10.
First we installed the AWS CLI and here is screenshoot of it.

![image](https://user-images.githubusercontent.com/60244009/79035948-c4751e80-7b88-11ea-88d3-78f6d1c726e1.png)



Now, To make sure we installed we had to run this command 'C:> aws --version' .

![image](https://user-images.githubusercontent.com/60244009/79035975-00a87f00-7b89-11ea-80cb-b5d6565fc64a.png)


As you see it says we have version 2.0.6 of AWS CLI.


**Step 3:**

• Now Quickly we had to do the Configuring of the AWS CLI.
As the results here is the screenshoot of it.

![image](https://user-images.githubusercontent.com/60244009/79036022-89271f80-7b89-11ea-9c84-9c3eac199da8.png)

Also, here setting the profile to default with this command 'aws s3 ls '.

![image](https://user-images.githubusercontent.com/60244009/79036060-f044d400-7b89-11ea-98e2-111fc1c2978a.png)




**Step 4:**

• Finally, we do some of backend commands.
Creating group named as "Lab10" with this command below:
'aws iam create-group --group-name Lab10'.
![image](https://user-images.githubusercontent.com/60244009/79036080-25e9bd00-7b8a-11ea-8cf6-d2b38457e047.png)


Here result on AWS website account appears of group created.

![image](https://user-images.githubusercontent.com/60244009/79036102-6f3a0c80-7b8a-11ea-847b-95ef29d3b415.png)

and Perfectly Done!!


For video check this link below:

[Click Here ](https://www.youtube.com/watch?v=WP7FQC7uP0w&feature=youtu.be)


Source Code:

[Click Here](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_10)

### **Conclusion:**

In conclusion, we were able to do lab 10 and do AWS Lambda. and learn how to create AWS account and manage it from cmd on our machine, also learned how to do some of backend commands. The lab 10 is easy to preformed and wasn't hard at all just takes time to do.