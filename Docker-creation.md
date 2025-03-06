Docker Image Creation and Deployment
Introduction
This is a step-by-step instructions on how to build, tag, push, and run a Docker image for TraffiTrack Website(Project 1). The process includes:

Building a Docker image for a React project.
Running the container locally.
Pushing the image to Docker Hub.

Step 1: Create a Dockerfile
The Dockerfile is used to build the Docker image. Below is the Dockerfile for a React app:
![Dockerfile](https://res.cloudinary.com/dkywed6i2/image/upload/v1741247059/Screenshot_2025-03-05_at_11.13.08_PM_d935rd.png)


Step 2: Build the Docker Image
Run the following command to build your Docker image:
docker build -t project1 .
![DockerImage](https://res.cloudinary.com/dkywed6i2/image/upload/v1741247161/Screenshot_2025-03-05_at_11.14.51_PM_pngckh.png)

Step 3: Run the Docker Container Locally
To test the application locally, run:
docker run -p 80:80 project1
![Running the Docker Container](https://res.cloudinary.com/dkywed6i2/image/upload/v1741247161/Screenshot_2025-03-05_at_11.15.16_PM_phy2hc.png)

Step 4: Tag and Push to Docker Hub
Tag the image before pushing:
"docker tag project1 your-dockerhub-username/project1"
"docker push your-dockerhub-username/project1"
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741247161/Screenshot_2025-03-05_at_11.17.31_PM_iszij7.png)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741254854/Screenshot_2025-03-06_at_1.53.54_AM_ys4j9x.png)

