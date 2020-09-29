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
![Open Console](https://drive.google.com/file/d/1kKST8az2b0IwYFndcwfJRUCZz4daF5-X/view?usp=sharing)

Step 2: Select S3 under Storage category

Step 3: Click on Create bucket button

Step 4: Enter a bucket name


Step 5: Click on create


Step 6: Click on upload button to upload the files

Step 7: Add the files that need to be uploaded



Step 8: Once all the files are uploaded, click on a file and then go to Permissions section and click on the radio button in the Public access section.


Step 9: Then click on the check box next to Read Object and click on save.

Step 10: Now click on the bucket on the top left corner and click on Permissions tab and click on edit.

Step 11:  Uncheck the check box next to Block all public access and click on save.

Step 12: Now, type confirm and press confirm button.

Step 13: Public access has been granted now.

Step 14: Now click on the file and go to Overview and click on the Object URL. The image should be displayed.



# How to Create EC2 Instance
Below are the steps that need to be followed to create and AWS EC2 instance.








Step 1: Go to  AWS Console and click on Launch Instance

Step 2: Select the Ubuntu Server 20.04 LTS AMI




Step 3: Click on Launch


Step 4: Edit the Configure Security Groups and click on Review and Launch

Step 5: Now Click on Create a new pair key, provide a name for the key pair and click on download key pair.



Step 6: After downloading, select Choose an existing pair and Select the new downloaded key pair and click on launch Instances.

Step 7: Instance has been successfully launched.

Step 8: Click on view Instances

Step 9: Select the Instance created and click on connect.

Step 10:  Copy the ssh link from SSH client tab and run the command in the terminal. This will successfully launch the new Ubuntu Instance.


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
# App Demonstration
# What happens when an instance stops running? What shall I do?

When an instance stops, the environment and the data we have are lost due to which we need to follow all the previously mentioned steps to set up the instances again.
 In order to avoid re-set up of the environment and data, our own AMI can be created.

For this, select the instance, click on Action dropdown and select Image. Then click on create image.

This will take us to the page where we provide the name of the image then finally create the image.
Now, to access the image we need to click on AMI under Images in the left side of the screen like shown below.

Clicking on AMIs will take us to the page which lists all the images that have been created. Now, to create an instance with an image, select the image and click on ‘Launch’.

Now, we have to follow the previously mentioned steps to configure the instance. Once the instance is created, we are able to access the instance through SSH terminal.  After login in, we should be able to see the environments and files still there and therefore nothing needs to be re-downloaded.

# What happens when you reboot an instance? What can be done?

When an instance reboots, the IP address of that instance changes and therefore, we need to find the new public IPv4 to access the app. For this, we use Elastic IP.

First, Click on Elastic IPs under Network and Security Category.

Now, choose the Elastic IP just created and click on ‘Action’. Then click on the ‘Associate Elastic IP Address’ option.


Now, choose the instance that needs to be binded with the Elastic IP Address and click on Associate.

The app can now be accessed using the Elastic IP.

