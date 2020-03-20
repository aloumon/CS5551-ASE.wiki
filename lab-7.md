# Lab7 Deploy NodeJS on AWS
## Team Lab Detail
•	Abbas Alshaikh 
https://github.com/Alshaikh1abbas/CS5551-ASE

•	Claude Aloumon
 https://github.com/aloumon/CS5551-ASE

## REquirement 
1. Create account on aws
1. Launch an EC2 instance
1. SSH into your instance
1. Install Node.js
1. Install Git and clone repository from GitHub
1. Start the node.js app
1. Keep App running using Pm2

## Step-By-Step:
Here is list of screenshot displaying steps & some results at end.

1.Create account on aws.
After creating the account and providing all the required information and fill the signup form we jump to next step.
![image](https://user-images.githubusercontent.com/60244009/77143898-75890d00-6a52-11ea-84b6-165c38ea402a.png)

2.Launch an EC2 instance.
We had choose Amazon Machine Image for launching our instance.
And Next Add Storage button.
After generating the key pair we clicked on Launch Instances button.
![image](https://user-images.githubusercontent.com/60244009/77144174-268fa780-6a53-11ea-86d7-c272c5bff989.png)

![image](https://user-images.githubusercontent.com/60244009/77144209-3e672b80-6a53-11ea-8d97-b2b14218d56a.png)

3.SSH into your instance.
we used putty app to be connected with our EC2 remote server.

![image](https://user-images.githubusercontent.com/60244009/77144658-77ec6680-6a54-11ea-9f42-6cbe9d2d89f2.png)


4.Install Node.js.

Then, we installed node by typing “node -v ” on our terminal, and showed we on v12.4.0 on terminal.

![image](https://user-images.githubusercontent.com/60244009/77144879-0365f780-6a55-11ea-805a-9c65b9470164.png)

5.Install Git and clone repository from GitHub.

as we did in prevous labs we installed and git and clone from github too.
Now the command to install was 'sudo apt-get install git'
Then, CLONE APP ON SERVER. 'git clone https://aemwaqas60@bitbucket.org/aemwaqas60/node-basics.git'
After cloning the repository, we run 'cd node-basics' command.

![image](https://user-images.githubusercontent.com/60244009/77145056-812a0300-6a55-11ea-8275-14550f02d665.png)

6.Start the node.js app.
Now, we run the following command inside our project directory:
'npm install'
'node app.js'

![image](https://user-images.githubusercontent.com/60244009/77145270-00b7d200-6a56-11ea-84db-f7027bb87879.png)

7.Keep App running using Pm2.
Finally, access the web after typing those commands in same order.
'npm install pm2 -g'
'sudo pm2 start app.js'
'sudo pm2 startup'
'PM2 list'

![image](https://user-images.githubusercontent.com/60244009/77145458-9c494280-6a56-11ea-93a3-50dbf812d1de.png)

### For Video, Please check the link below

[click this link](https://youtu.be/A-F-Qkx8lJ4)
### For code and file, please check the link below
[click link](https://github.com/aloumon/CS5551-ASE)
## Conclusion
    The process was easier to realize.