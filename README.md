<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy an App with Docker

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eb)

**Author:** Nilaksh Pathak  
**Email:** nilaksh2004@gmail.com

---

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_c4df13c84)

---

## Introducing Today's Project!

### What is Docker?

Docker is a containerization platform that allows applications and their dependencies to be packaged into portable containers. It is useful because it ensures applications run consistently across different environments, simplifies deployment, and reduces compatibility issues. I used Docker in this project to package my web application into a container image and run it reliably both locally and on AWS Elastic Beanstalk.


### One thing I didn't expect...

One thing I didn't expect in this project was how easy Elastic Beanstalk made the deployment process. After uploading my application, AWS automatically handled the infrastructure setup, instance provisioning, and application deployment, allowing me to focus on the application itself rather than managing servers manually.

### This project took me...

This project took me approximately 2 hours to complete. The most challenging part was understanding how Docker images, containers, and Elastic Beanstalk work together to deploy an application. It was most rewarding to see my Dockerized application successfully deployed and accessible through a public URL, and to update the live application by making changes and redeploying a new version.

---

## Understanding Containers and Docker

### Containers

Containers are lightweight, isolated environments that run applications together with everything they need to work.

Normally, an application depends on things like specific libraries, programming language versions, and system settings. If those differ between computers, the application might break.

A container bundles the application and its dependencies into a single package and runs it in its own isolated environment. This means the application behaves the same way on your laptop, a teammate's computer, a test server, or a production server.

A container image is a packaged file that contains an application, its dependencies, libraries, and configuration files needed to run it. It serves as a blueprint for creating containers, ensuring the application runs consistently across different environments.

### Docker

Docker is a platform for creating, running, and managing containers. It allows developers to package an application together with all of its dependencies, libraries, and configuration so that it runs consistently across different environments.

Docker Desktop is the application you install on your Windows or Mac computer to use Docker easily.

The Docker daemon is the background service that manages Docker operations on a host machine. It is responsible for building, running, and managing Docker containers, images, networks, and volumes. The daemon listens for Docker commands and executes them, enabling applications to run in isolated and consistent environments.

---

## Running an Nginx Image

Nginx is a high performance web server that is used to serve web content, handle incoming requests, and deliver webpages to users. It can also function as a reverse proxy, load balancer, and caching server, making it a popular choice for hosting and managing web applications.

The command I ran to start a new container was docker run -d -p 80:80 nginx. This command launched an Nginx container in detached mode (-d) and mapped port 80 on my local machine to port 80 inside the container (-p 80:80), allowing me to access the Nginx web server through my browser.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_6245f5bb10)

---

## Creating a Custom Image

The Dockerfile is a text file that contains a set of instructions for Docker to build a custom container image. It defines the base image, application files, dependencies, configuration settings, and commands needed to create a containerized application environment.

My Dockerfile tells Docker three things: first, which base image to use as the foundation for the container; second, which application files should be copied into the container; and third, how the application should be started when the container runs. These instructions allow Docker to build a custom image that can run my application consistently.

The command I used to build a custom image with my Dockerfile was docker build -t my-image .. The -t option assigns a name (tag) to the image, making it easier to identify and use later. The . at the end of the command means Docker should use the current directory as the build context, which includes the Dockerfile and any files needed during the image build process.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_4c741d1913)

---

## Running My Custom Image

There was an error when I ran my custom image because port 80 was already being used by an existing Nginx service on my machine. This prevented Docker from binding the container to that port. I resolved this by stopping the Nginx service that was using port 80 and then running the container again successfully.

In this example, the container image is the custom image I built from my Dockerfile, which contains the application files and configuration needed to run the app. The container is the running instance of that image, where the application is actively executing and serving content to users.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_74b5c3d619)

---

## Elastic Beanstalk

Elastic Beanstalk is an AWS service that simplifies application deployment and management. It automatically handles infrastructure provisioning, load balancing, scaling, monitoring, and application updates, allowing me to focus on developing and deploying my application rather than managing servers.


Deploying my custom image with Elastic Beanstalk took me approximately 5–10 minutes. During this process, Elastic Beanstalk automatically created the required infrastructure, deployed my Docker container, and generated a public URL that made my application accessible on the internet.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_26d5573b23)

---

## Deploying App Updates

I customized my application's index.html file by adding a new header section and an image. The header provided additional content and structure to the webpage, while the image made the application more visually appealing and personalized. After saving the changes, I verified them in my browser before redeploying the updated version with Elastic Beanstalk.

I deployed the updated version of my application by creating a new ZIP file containing the modified index.html file and uploading it to my existing Elastic Beanstalk environment. I then created a new application version and deployed it through the Elastic Beanstalk console, which automatically updated the live application with my latest changes.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-compute-eb_5b7034684)

---

---
