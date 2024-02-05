# Docker Compose Configuration Guide <img src="https://miro.medium.com/v2/resize:fit:700/1*s8I4jBW2KKP687LqWh3OtQ.png" width="45" align="right">

![Docker Image](https://quintagroup.com/cms/technology/Images/docker-compose-button.jpg)

This document provides information on configuring and using Docker file for a container setup for a nextJs app

## Docker File

A Dockerfile is a text document containing all the commands you would normally execute manually to build a Docker image. Docker can build images automatically by reading the instructions from a Dockerfile.

```yaml
## the node version i'm using as a parent image

FROM node:20-alpine
## add the path of the project

WORKDIR /app
## copy of package.json

COPY package.json ./
COPY package-lock.json ./

## install the app depandencies

RUN npm install --production

## Copy the rest of the application code to the container

COPY . .
## the port

EXPOSE 3000
## The command for running the app

CMD ["npm", "run", "dev"]

```
## Explanation of Docker File

```FROM node:20-alpine```: Specifies the base image for the Docker image, using Node.js version 20 based on the Alpine Linux distribution.

```WORKDIR /app```: Sets the working directory inside the container to /app. Subsequent commands will be executed in this directory.

```COPY package.json ./ and COPY package-lock.json ./```: Copies the package.json and package-lock.json files from the local machine to the /app directory inside the container.

```RUN npm install --production```: Installs the application dependencies using the npm install command with the --production flag, which skips the installation of development dependencies.

```COPY . .```: Copies the entire local directory (current context) to the /app directory inside the container. This includes the application code, configuration files, and other necessary files.

```EXPOSE 3000```: Informs Docker that the container will listen on port 3000 at runtime. This is a documentation feature and doesn't actually publish the port to the host machine.

```CMD ["npm", "run", "dev"]```: Specifies the default command to run when the container starts. In this case, it runs the npm run dev command, assuming it is defined as a script in your package.json file.

## Commands of Docker File

- #### 1. Build Images and Start Containers

    ```bash
    docker-compose up
    ```

This will launch the application containers in detached mode.

- #### 2. Access the Application

  - Web Application: http://localhost:your-port (replace `your-port` with the specified port in `.env`)

- #### 3. Stopping the Application

  - To stop the application and remove the containers, run:

    ```bash
    docker-compose down
    ```
  - Rebuild and restart the Docker containers:

    ```bash
    docker-compose down
    docker-compose build
    docker-compose up -d
    ```