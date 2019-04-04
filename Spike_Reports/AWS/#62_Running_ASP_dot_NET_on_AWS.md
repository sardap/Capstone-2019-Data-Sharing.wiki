# Spike #62 - Running ASP .NET on AWS

>*Shane Vincent - 03/04/2019*
>*Nhi Nguyen - 03/04/2019*

## Goals / Deliverables

There are several systems that we could use to run .NET core on AWS. 
Any selected must meet these requirements:
* Must be able to run .NET Core
* Must have support for .NET Core identity
* Must be able to get access to a web server and database
	 
Have decided to use AWS Elastic Beanstalk
* Can run .NET Core
* Apps running on AWS Elastic Beanstalk can be made with Cognito
* Can run coupled with AWS RDS (database) and a web server

## Technologies, Tools and Resources Used
	
* [Hosting a .NET application on AWS](https://aws.amazon.com/getting-started/projects/host-net-web-app/)
* [Setting up the AWS toolkit for Visual Studio](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/setup.html)
* [How to deploy a .NET application to Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.quickstart.html)
	
## What we found out
	
How to setup an AWS Elastic Beanstalk server:
Requirements:
* An AWS account
	
Costs:
* Cost estimate is $0.09 to setup the server, assuming we follow the recommended configurations, and that we terminate all resources within 1 hour of completing the project.
* It is predicted to cost roughly $53 to run the server constantly for a month.

### Creating the environment ###

* Open the [Elastic Beanstalk Console](console.aws.amazon.com/elasticbeanstalk/home#/newApplication?applicationName=tutorials&environmentType=LoadBalanced)
	
* For Platform, select .NET from the dropdown.
* When setting up a sample environment, I setup a Sample application as the Application Code. Here, it is possible to upload our own .NET code.
* Click Review and Launch.
	
### Adding a database (RDS) to the environment (May not be required) ###
* Select Modify under the Database tab.
* If loading from a database snapshot, select that from the Snapshot dropdown.
* Enter a Username and Password.
* If you plan on loading this database again in the future, select Create Snapshot from the Retention dropdown. Otherwise, select Delete.
* Click Save.
* Click Create App to create the environment
	
Creating the environment will take about 10 minutes to complete. Once it is completed, the environment information that is displayed at the top of the page will reveal the URL of the web server that is running: (here)[http://tutorials-env.xg7ncc92bz.us-east-2.elasticbeanstalk.com]
![image](https://user-images.githubusercontent.com/48175765/55474069-00af9e00-565c-11e9-8e6f-db45f506bd76.png)

Navigate to the URL and this message will be displayed if the server is running successfully:
![image](https://user-images.githubusercontent.com/48175765/55474082-086f4280-565c-11e9-8ea0-08517340876d.png)

### Uploading to the Server ###

Code can be uploaded and deployed straight on the web interface or can be deployed through the AWS toolkit for Visual Studio.

### Upload from the web interface ###
* Go to aws.amazon.com and login.
* Select Elastic Beanstalk from the Services tab.
* Click on the environment that is running.
* Click on the Upload and Deploy button.
* Select a source bundle you wish to upload and give it a label. In order to create a source bundle, follow the instructions [here](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.quickstart.html)
* There are more options available under Deployment Preferences. Investigate them to see if they are anything you are interested in when deploying.
* Click on the Deploy button.
* While the application is deploying:
![image](https://user-images.githubusercontent.com/48175765/55474102-1624c800-565c-11e9-8bbc-e5587a90c1e2.png)

### Visual Studio's AWS toolkit ###
* Download and configure the [AWS Visual Studio Toolkit](http://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/getting-set-up.html)
![image](https://user-images.githubusercontent.com/48175765/55474117-2177f380-565c-11e9-8068-badf88a73ef8.png)

* In Visual Studio, open your project.
* On the View Menu, choose Solution Explorer.
* Expand the Solution of your project.
* Right click on your App and then select Publish to AWS.
![image](https://user-images.githubusercontent.com/48175765/55474131-29d02e80-565c-11e9-9b33-ccb84f5d6be0.png)

* On the Publish to AWS Elastic Beanstalk page, for Target Deployment, choose the environment that we have created, then click Next.
![image](https://user-images.githubusercontent.com/48175765/55474145-32286980-565c-11e9-9d1f-49939b49e95d.png)

* On the Application Options page, accept all of the defaults and then choose Next.
* On the Review page, choose Deploy.
* After deployment, the Output box displays feedback.
![image](https://user-images.githubusercontent.com/48175765/55474157-38b6e100-565c-11e9-80da-912f0c3f3746.png)

* Check the [Elastic Beanstalk Console](https://console.aws.amazon.com/elasticbeanstalk) to see if the application was successfully deployed.

### Terminating the Environment ###
If you wish to terminate the environment. If you are interested in saving the database in a snapshot, ensure that in the configuration of the database it is set to be snapshotted, rather than deleted.

* Go to the [Elastic Beanstalk Console](https://console.aws.amazon.com/elasticbeanstalk)
* Click on the Environment
* Click on Actions and then click Terminate Environment.
