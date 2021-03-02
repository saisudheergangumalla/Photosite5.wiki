# ISSUE 1 - what happens when an instance stops running?

To prevent re-setup for our environment and data. We can create our own AMI.
![image](https://user-images.githubusercontent.com/79665183/109693557-a74d9380-7b3e-11eb-97ca-1bae2d16fb65.png)


Just right click on your running EC2 instance, and attend “Image” -> ”Create Image”.Notice that, your EC2 instance is going to be shut down during the image creation process.

After a few minutes, your AMI is prepared to place it into use. Click on “Image” => “AMIs”
![image](https://user-images.githubusercontent.com/79665183/109693832-f8f61e00-7b3e-11eb-817d-4c33f85c406d.png)


You can see your just created AMI is there.
![image](https://user-images.githubusercontent.com/79665183/109694008-26db6280-7b3f-11eb-91e2-4ad23f4f69db.png)


To configure a replacement EC2 instance press "Launch". This instance can be added to the existing security group. Now we can access this instance through the ssh terminal after a few minutes setting up the instance. Please log in and verify After several minutes for setting up a new instance. We are free to access that instance through the ssh terminal. Let’s log in and check.

### sudo service docker start
And then, run the rails service directly,

### sudo docker run -it -p 3000:3000 sramini2/Photosite5
And let’s check to EC2-IP:3000. Yeah! It’s working! Now, you are free to turn off any EC2 instance if you like!.

## Uploading EC2 Instance to S3 bucket
* S3 bucket needs to be created in the same AWS Region the EC2 instance is running.
* "vmimport" IAM role needs to be created with a trust policy trust-policy.json that further allows the VM import service to assume the role.
* "vmimport" IAM policy should now be attached to the IAM role to grant permissions.
* Upload the image to S3 bucket
* Run the AWS CLI command import-image from the client machine
* Run the AWS CLI command describe-import-image-tasks to check the import task status
* After the image is imported as an AMI, follow the instructions for Launching Your Instance from an AMI.


# ISSUE 2 - what happens when you reboot an instance and what can be done?

Option - Use Elastic IP
Go to EC2 console, Press on the [Elastic IPs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html).

![image](https://user-images.githubusercontent.com/79665183/109694123-4a061200-7b3f-11eb-9427-ff76623d9f30.png)


And press Allocate elastic Ip addresses. Right-click on that address item, and select Associate elastic Ip address. So now the instance can be chosen to set up it with IP address
![image](https://user-images.githubusercontent.com/79665183/109695150-6fdfe680-7b40-11eb-8cdf-ab0f0dafefbe.png)
![image](https://user-images.githubusercontent.com/79665183/109695283-9140d280-7b40-11eb-8237-c686e58b99ba.png)
![image](https://user-images.githubusercontent.com/79665183/109695421-b7ff0900-7b40-11eb-8eb1-6c953fd13628.png)

![image](https://user-images.githubusercontent.com/79665183/109695527-da912200-7b40-11eb-99cd-d0d543955939.png)
The instance is now binded with a “static” IP address. This can stop/restart at any time without changing our public IP address.
Elasticbeanstalk vs Ec2
EC2 is a service that allows us to provision the VPC's whereas Elastic Beanstalk is an abstraction layer that provides certain features on top of EC2
In EC2 user has full control over the machine and hence need to take care of setting up security groups and load balancer whereas in Elastic Beanstalk all this comes as automated and the user just need to focus on the application rather the infrastructure. If you need more details on the implementation please refer to the below links which I used as a reference. [Ref](https://dev.to/farleyknight/how-to-deploy-a-rails-application-to-aws-with-docker-part-3-goh)

