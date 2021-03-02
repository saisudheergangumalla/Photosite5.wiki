# Dockerize

> Docker allows you to package up an application or service with all of its dependencies into a standardized unit which is called a Docker image.
> The Docker image contains everything the application needs to run is included Eg. the code, runtime, system libraries, and anything else you would install on a server to make it run if you weren’t using Docker.
> Once the Docker is installed and running successfully in your machine, Create a docker file.
> A Dockerfile is a way to describe a docker image that contains all the commands that you would need to install the programs and libraries.
> Dockerfile starts with a basic image, in this case, we're using ruby:2.7.2-alpine and write the code to install all dependencies of the application to run successfully.

## a). Build and Run a Docker image
After creating Dockerfile build a Docker image for photosite rail application using the commands
-Creating and running, pushing image
docker build -t sameeraafroze/photositeproject:1.0 .
docker run sameeraafroze/photositeproject:1.0
docker push sameeraafroze/photositeproject:1.0

-Build and run the image
docker-compose build

docker-compose run web rails db:create db:migrate

docker-compose up


## b) Docker running in Docker Desktop
By giving above commands new folder is created in Docker desktop and it will be running


## c)By this our project will be running in local machine using Docker as shown below.



