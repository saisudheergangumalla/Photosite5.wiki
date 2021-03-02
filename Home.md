# Project R_AWS - Simple PhotoSite in Ruby on Rails deploying to AWS
In this project, we will create a Ruby on Rails application that implements only a part of a Photo Sharing site specifically only the comments section with data that already entered into an SQL-Lite database.

[Dockerize Rails application  ](https://github.com/saisudheergangumalla/Photosite5/wiki/Dockerize)

[Bucket S3 Images Upload in Rails Application  ](https://github.com/saisudheergangumalla/Photosite5/wiki#creates3bucket-)

[Demonstration of EC2 launching Instance](https://github.com/saisudheergangumalla/Photosite5/wiki/EC2Instance)

[Connecting EC2 with Putty and Running Docker](https://github.com/saisudheergangumalla/Photosite5/wiki/LoginEC2usingPutty)

[Demonstration of Application working successfully deployed via Docker on Ec2](https://github.com/saisudheergangumalla/Photosite5/wiki/TestRailsApplication)

## 1. YouTube Video
[Group 5 YouTube Video](https://www.youtube.com/watch?v=UXZGyMnqNC4)

## 2. Develop the Photosite app with the image files stored in AWS S3 services.
All the necessary data related to the photosite application should be stored under the SQL-Lite database. Configure the rails application and make sure it is connected to the database successfully. The core logic needs to be implemented.
Host Images on Amazon S3 and access the image using a generated public link in code.
Steps to host the images on S3 are listed below:
### CreateS3Bucket : 
Click Create Bucket, enter the name of the bucket and choose Region: US Standard
![image](https://user-images.githubusercontent.com/79665183/109681593-79625200-7b32-11eb-80e0-dceb292f2f9c.png)


### Upload folder images to the S3 Bucket : 
Once created, click on the bucket name in the list on the left and add the folder then click Upload
![image](https://user-images.githubusercontent.com/79665183/109681923-cba37300-7b32-11eb-910e-6cafbe1101fb.png)


### Public access to images
Make all the uploaded folder to the public by clicking on permissions —> Deselect Block all public access and return to overview select folder and then click on Actions and select Make public option. By this, all the images in the folder made public.
![image](https://user-images.githubusercontent.com/79665183/109682526-5a17f480-7b33-11eb-8abe-c9a1c4de26a7.png)


### We can access S3 uploaded images using the object URL as shown below. So we can use these in our project.

![image](https://user-images.githubusercontent.com/79665183/109682742-8cc1ed00-7b33-11eb-9652-f8258f2bc870.png)
