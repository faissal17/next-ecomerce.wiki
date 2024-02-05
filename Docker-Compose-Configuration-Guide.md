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
