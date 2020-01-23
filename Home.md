Welcome to the MyCircleCI wiki!

# Documentation of local environment setup for snowplow project

## Contents

1. [Introduction](#1-introduction)

    1.1 [Getting started with DynamoDB local Docker](#11-getting-started-with-dynamodb-local-docker)

     * [Reference to install Docker](#111-reference-to-install-docker)

     * [Common Errors](#112-common-errors)

     * [Starting Docker service and Enabling Hyper-V](#113-starting-docker-service-and-enabling-hyper-v)

     * [Example docker-compose.yml](#114-example-docker-composeyml)


    1.2. [Getting started with Aigis](#12-getting-started-with-aigis)

## Local Setup Mannual

### 1. Introduction
Through this wiki I'll discuss how to setup local environment Dynamodb with the projects Aigis, Snowplow-API and Snowplow-Console.

#### Check Requirements
※ NodeJS

※ NPM

※ Docker

Environment OS : Window 10 Pro

**Aigis** : Dynamodb localhost:8000 ( dynamodb admin [ GUI ] : localhost:8001 )	
						
**Snowplow-API** ( ---map, ---report branch ) : localhost:3000 ( try to connect to localhost:8000 as dynamodb endpoint )							
If you want to change dynamodb endpoint, it means that you changed aigis configure,							
you need to change all endpoint in models like below:							
https://github.com/TheDesignium/snowplow-api/blob/develop/models/car.js	
<pre>						
const documentClient = new AWS.DynamoDB.DocumentClient({							
  apiVersion: '2012-08-10',							
  region: 'ap-northeast-1',							
  endpoint: process.env.IS_LOCAL ? 'http://localhost:`XXXX` ' : undefined 							
});
</pre>							
snowplow-console ( feature/201909/y-watanabe ) : localhost:8080 ( try to connect to localhost:3000 as api endpoint )							



### 1.1. Getting started with DynamoDB local Docker
DynamoDB local Docker image enables you to get started with DynamoDB local quickly by using a docker image with all the DynamoDB local dependencies and necessary configuration built in. The new Docker image also enables you to include DynamoDB local in your containerized builds and as part of your continuous integration testing.

#### 1.1.1 Reference to install Docker
For docker installation, see https://docs.docker.com/docker-for-windows/install.

#### 1.1.2 Common Errors
Errors|Images
---|---
Connection Error| ![image](https://user-images.githubusercontent.com/45625508/72789180-99ea8800-3c61-11ea-908e-37bace7e66ee.png)
Docker Service Error| ![image](https://user-images.githubusercontent.com/45625508/72885309-0df66000-3d36-11ea-8aa6-56c1d946672d.png)
Hyper-V Error| ![image](https://user-images.githubusercontent.com/45625508/72885321-12227d80-3d36-11ea-9902-499eaf96b328.png)

#### 1.1.3 Starting Docker service and Enabling Hyper-V

##### Starting Docker service
You can start docker service from 
   1. Win+R
   2. Type services.msc in cmd, and then Start (Docker Desktop Service).

![image](https://user-images.githubusercontent.com/45625508/72887528-4861fc00-3d3a-11ea-88c5-d899e51bcb9a.png)

##### Enabling Hyper-V through Settings
1. Right click on the Windows button and select ‘Apps and Features’.

2. Select **Programs and Features** on the right under related settings.

3. Select **Turn Windows Features on or off**.

4. Select **Hyper-V** and click **OK**.

![image](https://user-images.githubusercontent.com/45625508/72953070-50657e80-3dc2-11ea-842e-270f4f12ce4d.png)

You can learn more in https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v.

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







