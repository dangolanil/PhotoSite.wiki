Table of Contents
Introduction and Purpose	1
How to set up S3 bucket	1
How to Create EC2 Instance	10
Working with Docker	18
Creating docker image and pushing it to Docker	18
Installing Docker on EC2 Instance	18
Things that are not working	20
App Demonstration	20
What happens when an instance stops running? What shall I do?	20
What happens when you reboot an instance? What can be done?	20

# Introduction and Purpose

This is a simple Photo Site application in Ruby on Rails which is deployed in AWS. The purpose of this project is to demonstrate the completion of a Ruby on Rails application implementing a little of a Photo Sharing Site along with the data that was pre-entered into a SQL-Lite Database. This project teaches the basics of Ruby on Rails and how to deploy such applications to AWS EC2. It also teaches how to set up an S3 bucket and store the photo files there which are then referenced inside the database entries appropriately.

# How to set up S3 bucket
S3 bucket has been used in this project to store all the photo files used in this project. Below is the step wise procedure on how to set up the S3 bucket.

Step 1: Open the AWS Console
![1](https://user-images.githubusercontent.com/12026879/94573243-c01beb00-0226-11eb-8013-764a406d8354.png)

Step 2: Select S3 under Storage category
![2](https://user-images.githubusercontent.com/12026879/94573349-db86f600-0226-11eb-8b88-24730360c073.png)
Step 3: Click on Create bucket button
![3](https://user-images.githubusercontent.com/12026879/94573360-de81e680-0226-11eb-9044-83e25ecb14b5.png)
Step 4: Enter a bucket name
![4](https://user-images.githubusercontent.com/12026879/94573367-e0e44080-0226-11eb-825a-7b522c2b6c5b.png)

Step 5: Click on create
![5](https://user-images.githubusercontent.com/12026879/94573376-e3df3100-0226-11eb-9ef0-1de8c30d2cbf.png)

Step 6: Click on the bucket created then click on upload button to upload the files
![6](https://user-images.githubusercontent.com/12026879/94573395-e6da2180-0226-11eb-8a2a-122c598ea817.png)
![7](https://user-images.githubusercontent.com/12026879/94573569-138e3900-0227-11eb-95d7-01c1a96f4010.png)
Step 7: Add the files that need to be uploaded

![8](https://user-images.githubusercontent.com/12026879/94573592-18eb8380-0227-11eb-8fdb-d90ce5955538.png)

Step 8: Once all the files are uploaded, click on a file and then go to Permissions section and click on the radio button in the Public access section.
![9](https://user-images.githubusercontent.com/12026879/94573613-1db03780-0227-11eb-858a-d5233ff10dc6.png)
![10](https://user-images.githubusercontent.com/12026879/94573631-2274eb80-0227-11eb-817b-67f3161cfd40.png)
![11](https://user-images.githubusercontent.com/12026879/94573652-26087280-0227-11eb-8c24-306ea9fb219d.png)
![13](https://user-images.githubusercontent.com/12026879/94573677-2b65bd00-0227-11eb-872c-9b520bb48d72.png)
Step 9: Then click on the check box next to Read Object and click on save.
![14](https://user-images.githubusercontent.com/12026879/94573691-30c30780-0227-11eb-851b-225003491e7c.png)

Step 10: Now click on the bucket on the top left corner and click on Permissions tab and click on edit.
![17](https://user-images.githubusercontent.com/12026879/94573717-34ef2500-0227-11eb-884c-897348d90b5f.png)
![18](https://user-images.githubusercontent.com/12026879/94573738-39b3d900-0227-11eb-8524-ac595d6a3000.png)
![19](https://user-images.githubusercontent.com/12026879/94573755-3f112380-0227-11eb-8b53-14b803f4e6cf.png)
![20](https://user-images.githubusercontent.com/12026879/94573777-446e6e00-0227-11eb-86d2-b6a363976529.png)

Step 11:  Uncheck the check box next to Block all public access and click on save.
![21](https://user-images.githubusercontent.com/12026879/94573782-45070480-0227-11eb-8c6d-4c762687e892.png)

Step 12: Now, type confirm and press confirm button.
![22](https://user-images.githubusercontent.com/12026879/94573785-459f9b00-0227-11eb-9594-049e6195de29.png)
Step 13: Public access has been granted now.
![23](https://user-images.githubusercontent.com/12026879/94573789-459f9b00-0227-11eb-91b8-ea052c527c6a.png)
Step 14: Now click on the file and go to Overview and click on the Object URL. The image should be displayed.

![24](https://user-images.githubusercontent.com/12026879/94573791-46383180-0227-11eb-9892-96a5361a2a95.png)
![25](https://user-images.githubusercontent.com/12026879/94573794-46d0c800-0227-11eb-8dab-32ebc6f5dd63.png)
![26](https://user-images.githubusercontent.com/12026879/94573796-46d0c800-0227-11eb-94c8-b4ed4f87169c.png)
![27](https://user-images.githubusercontent.com/12026879/94573798-47695e80-0227-11eb-8c24-b144d5a9735d.png)



# How to Create EC2 Instance
Below are the steps that need to be followed to create and AWS EC2 instance.

Step 1: Go to  AWS Console and click on Launch Instance
![EC2-1](https://user-images.githubusercontent.com/12026879/94575308-f5c1d380-0228-11eb-94de-0242dee15ed4.png)

Step 2: Select the Ubuntu Server 20.04 LTS AMI

![EC2-2](https://user-images.githubusercontent.com/12026879/94575315-f8242d80-0228-11eb-850b-5ec83533178f.png)


Step 3: Click on Launch
![EC2-3](https://user-images.githubusercontent.com/12026879/94575319-f9555a80-0228-11eb-9c2d-3e3b302afd45.png)

Step 4: Edit the Configure Security Groups and click on Review and Launch
![EC2-4](https://user-images.githubusercontent.com/12026879/94575322-f9555a80-0228-11eb-9aec-c757dd9b6e7f.png)
Step 5: Now Click on Create a new pair key, provide a name for the key pair and click on download key pair.
![EC2-5](https://user-images.githubusercontent.com/12026879/94575323-f9edf100-0228-11eb-97fc-97fc8105bc43.png)
![EC2-6](https://user-images.githubusercontent.com/12026879/94575325-fa868780-0228-11eb-80fa-a6ad09eac1b6.png)
![EC2-7](https://user-images.githubusercontent.com/12026879/94575327-fa868780-0228-11eb-9fc8-a8f07018e7d8.png)


Step 6: After downloading, select Choose an existing pair and Select the new downloaded key pair and click on launch Instances.
![EC2-8](https://user-images.githubusercontent.com/12026879/94575329-fb1f1e00-0228-11eb-9808-844e97dac406.png)
Step 7: Instance has been successfully launched.
![EC2-9](https://user-images.githubusercontent.com/12026879/94575330-fbb7b480-0228-11eb-871f-bd60e0ed3772.png)
Step 8: Click on view Instances
![EC2-10](https://user-images.githubusercontent.com/12026879/94575331-fbb7b480-0228-11eb-9412-a90f6b1c04a5.png)
Step 9: Select the Instance created and click on connect.
![EC2-11](https://user-images.githubusercontent.com/12026879/94575336-fce8e180-0228-11eb-957e-87b7139dab48.png)

Step 10:  Copy the ssh link from SSH client tab and run the command in the terminal. This will successfully launch the new Ubuntu Instance.

![Instance Connect](https://user-images.githubusercontent.com/12026879/94575339-fce8e180-0228-11eb-9c38-b7f08f67dc59.png)
# Working with Docker

## Creating docker image and pushing it to Docker
### Create a docker file
Use the following command in the terminal to build the image

	docker build -t anildangol/photosite .
This successfully creates a local docker image called “anildangol/photosite”.
Run the following command to launch the container from the newly built image
	
	docker run -p 3000:3000 anildangol/photosite
To publish the docker image run the following command

	docker login
Now, enter the Docker hub username and password.
Push the docker image to the registry by doing the following
docker push anildangol/photosite

## Installing Docker on EC2 Instance


In the above section, we went through the steps to connect the EC2 instance. Now, after successfully connecting, we need to install Docker in that instance. For this follow the following steps:
Update the existing list of packages 

	sudo apt update

install a few prerequisite packages which let apt use packages over HTTPS:
	sudo apt install apt-transport-https ca-certificates curl software-properties-common


add the GPG key for the official Docker repository to your system:

	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -


Add the Docker repository to APT sources:

	sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"


update the package database with the Docker packages from the newly added repo:
	sudo apt update
install Docker:
	sudo apt install docker-ce
Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running
	sudo systemctl status docker
For further information, you can go to the following URL:
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04


# Things that are not working

In this project, the coding and implementation of the photosite app is working properly as it was successfully run in the local machine. Setting up S3 Bucket and EC2 instances were successful as well. However, while deploying the project in the instance, there were few errors due to which deployment and execution of the project in the EC2 instance was not successful.

# Video Demonstration

[Application Demo 1](https://www.youtube.com/watch?v=ibGFE3i5lws)

[Application Demo 2](https://youtu.be/gxjJENRyWyY)


[Creating S3 bucket](https://www.youtube.com/watch?v=_645rgZ1gwI)

[Connecting to EC2 Instance](https://www.youtube.com/watch?v=bnDpFneveFc)
# What happens when an instance stops running? What shall I do?

When an instance stops, the environment and the data we have are lost due to which we need to follow all the previously mentioned steps to set up the instances again.
 In order to avoid re-set up of the environment and data, our own AMI can be created.
![instancestop-1](https://user-images.githubusercontent.com/12026879/94576096-d2e3ef00-0229-11eb-9345-7e4273d9c16e.png)
For this, select the instance, click on Action dropdown and select Image. Then click on create image.
![instancestop-2](https://user-images.githubusercontent.com/12026879/94576106-d4adb280-0229-11eb-84e0-63c0285f84ee.png)
This will take us to the page where we provide the name of the image then finally create the image.
Now, to access the image we need to click on AMI under Images in the left side of the screen like shown below.
![instancestop-3](https://user-images.githubusercontent.com/12026879/94576111-d5464900-0229-11eb-93cc-ad0e07e68d49.png)
Clicking on AMIs will take us to the page which lists all the images that have been created. Now, to create an instance with an image, select the image and click on ‘Launch’.
![instancestop-4](https://user-images.githubusercontent.com/12026879/94576115-d5dedf80-0229-11eb-8891-7ac8e76d92f6.png)
Now, we have to follow the previously mentioned steps to configure the instance. Once the instance is created, we are able to access the instance through SSH terminal.  After login in, we should be able to see the environments and files still there and therefore nothing needs to be re-downloaded.

# What happens when you reboot an instance? What can be done?

When an instance reboots, the IP address of that instance changes and therefore, we need to find the new public IPv4 to access the app. For this, we use Elastic IP.

First, Click on Elastic IPs under Network and Security Category.
![EIP-1](https://user-images.githubusercontent.com/12026879/94576372-1d656b80-022a-11eb-9ae1-8c5216af082c.png)
Now, choose the Elastic IP just created and click on ‘Action’. Then click on the ‘Associate Elastic IP Address’ option.
![EIP-2](https://user-images.githubusercontent.com/12026879/94576377-1dfe0200-022a-11eb-9964-d248691b2c7c.png)

Now, choose the instance that needs to be binded with the Elastic IP Address and click on Associate.
![EIP-3](https://user-images.githubusercontent.com/12026879/94576381-1e969880-022a-11eb-9673-40aa195972c6.png)
The app can now be accessed using the Elastic IP.

