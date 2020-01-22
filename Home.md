Welcome to the MyCircleCI wiki!

# Documentation of local environment setup for snowplow project

## Contents

1. [Introduction](#1-introduction)

    1.1 [Getting started with DynamoDB local Docker](#11-getting-started-with-dynamodb-local-docker)

* [Reference to install Docker](#111-reference-to-install-docker)

* [Errors](#112-errors)

* [Starting Docker service and Enabling Hyper-V](#113-starting-docker-service-and-enabling-hyper-v)

* [Example docker-compose.yml](#114-example-docker-composeyml)


    1.2. [Getting started with Aigis](#12-getting-started-with-aigis)

## Local Setup Mannual

### 1. Introduction
※ NodeJS

※ NPM

※ Docker

※ Environment OS : Window 10 Pro


### 1.1. Getting started with DynamoDB local Docker
DynamoDB local Docker image enables you to get started with DynamoDB local quickly by using a docker image with all the DynamoDB local dependencies and necessary configuration built in. The new Docker image also enables you to include DynamoDB local in your containerized builds and as part of your continuous integration testing.

#### 1.1.1 Reference to install Docker
For docker installation, see https://docs.docker.com/docker-for-windows/install.

#### 1.1.2 Errors
Errors|Images
---|---
Connection Error| ![image](https://user-images.githubusercontent.com/45625508/72789180-99ea8800-3c61-11ea-908e-37bace7e66ee.png)
Docker Service Error| ![image](https://user-images.githubusercontent.com/45625508/72885309-0df66000-3d36-11ea-8aa6-56c1d946672d.png)
Hyper-V Error| ![image](https://user-images.githubusercontent.com/45625508/72885321-12227d80-3d36-11ea-9902-499eaf96b328.png)

#### 1.1.3 Starting Docker service and Enabling Hyper-V
You can also start docker from 
   1. Win+R
   2. Type services.msc in cmd, and then Start (Docker Desktop Service).

![image](https://user-images.githubusercontent.com/45625508/72887528-4861fc00-3d3a-11ea-88c5-d899e51bcb9a.png)

#### 1.1.4 Example docker-compose.yml

<pre>
version: '3'

services:

  dynamodblocal:
    image: amazon/dynamodb-local
    ports:
      - <b>8004</b> :8000
    command: -jar DynamoDBLocal.jar -sharedDb

  dynamodbadmin:
    image: instructure/dynamo-local-admin
    ports:
      - 8001:8001
    environment:
      AWS_REGION: ap-northeast-1
      AWS_ACCESS_KEY_ID: ${AWS_ACCESS_KEY_ID}
      DYNAMO_ENDPOINT: http://dynamodblocal:8000
    depends_on:
      - dynamodblocal
</pre>

Default dynamodb local port is ```8000```. If that port ```8000``` is already in used, you will need to change. In above example, I've changed my dynamodb local port to ```8004```.


### 1.2. Getting started with Aigis
https://github.com/TheDesignium/aigis/wiki/Project-:-snowplow-(English-version)

When you run this command ``` npm run serve:dev ```, **serve:dev** will search





