Welcome to the MyCircleCI wiki!

# Documentation of local environment setup for snowplow project

## Contents

1. [Introduction](#1-introduction)

2. [Getting started with DynamoDB local Docker](#2-getting-started-with-dynamodb-local-docker)

     * [Reference to install Docker](#21-reference-to-install-docker)

     * [Common Errors](#22-common-errors)

     * [Starting Docker service and Enabling Hyper-V](#23-starting-docker-service-and-enabling-hyper-v)

     * [Example docker-compose.yml](#24-example-docker-composeyml)


3. [Project Configurations](#3-project-configurations)

     * [Aigis Project](#31-aigis-master-branch)

     * [Snowplow-API Project](#32-snowplow-api-develop-branch)

     * [Snowplow-Console Project](#33-snowplow-console-develop-branch)

## Local Setup Mannual

### 1. Introduction
Through this wiki I'll discuss how to setup local environment Dynamodb with the projects Aigis, Snowplow-API and Snowplow-Console.

#### Check Requirements
※ NodeJS

※ NPM

※ Docker

Environment OS : Window 10 Pro

### 2. Getting started with DynamoDB local Docker
DynamoDB local Docker image enables you to get started with DynamoDB local quickly by using a docker image with all the DynamoDB local dependencies and necessary configuration built in. The new Docker image also enables you to include DynamoDB local in your containerized builds and as part of your continuous integration testing.

#### 2.1 Reference to install Docker
For docker installation, see https://docs.docker.com/docker-for-windows/install.

#### 2.2 Common Errors
Errors|Images
---|---
Connection Error| ![image](https://user-images.githubusercontent.com/45625508/72789180-99ea8800-3c61-11ea-908e-37bace7e66ee.png)
Docker Service Error| ![image](https://user-images.githubusercontent.com/45625508/72885309-0df66000-3d36-11ea-8aa6-56c1d946672d.png)
Hyper-V Error| ![image](https://user-images.githubusercontent.com/45625508/72885321-12227d80-3d36-11ea-9902-499eaf96b328.png)

#### 2.3 Starting Docker service and Enabling Hyper-V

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

#### 2.4 Example docker-compose.yml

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


### 3. Project Configurations

#### 3.1 Aigis (master branch)

Dynamodb Local endpoint -> localhost:8000

Dynamodb Admin port [ GUI ] -> localhost:8001

##### _Step 1_ : Unzip **tmp.zip** under **Aigis**.

![image](https://user-images.githubusercontent.com/45625508/73165005-686e3280-4121-11ea-9902-2e5bdb9ce9d0.png)

##### _Step 2_ : Executing the commands

Commands|Images
---|---
npm install | ![image](https://user-images.githubusercontent.com/45625508/73165351-095ced80-4122-11ea-9634-af75d823a779.png)
npm run init | ![image](https://user-images.githubusercontent.com/45625508/73165368-0eba3800-4122-11ea-9c6e-5927684a1fee.png)
npm run build | ![image](https://user-images.githubusercontent.com/45625508/73165372-11b52880-4122-11ea-891d-7f917ca1bbf9.png)
npm run start:dev | ![image](https://user-images.githubusercontent.com/45625508/73165518-52ad3d00-4122-11ea-9863-682224541e58.png)

##### _Step 3_ : Creating tables 

`node dist/project/snowplow/create_dynamodb.js -c tmp/snowplow-api-old-serverless.yml`

`node dist/project/snowplow/create_dynamodb.js -c tmp/snowplow-api-new-serverless.yml`

`node dist/project/snowplow/create_dynamodb.js -c tmp/snowplow-ws-serverless.yml`

##### _Step 4_ : Importing data

`node dist/project/snowplow/etl_old_main.js`

`node dist/project/snowplow/etl_old_data.js`

`node dist/project/snowplow/etl_main.js`

`node dist/project/snowplow/etl_data.js`

You can also learn in https://github.com/TheDesignium/aigis/wiki/Project-:-snowplow-(English-version)
						
#### 3.2 Snowplow-API (develop branch)

```
$ npm install
$ sls dynamodb install --localPath ./bin
$ sls offline start
``` 

Local running port -> localhost:3000 ( this will try to connect to localhost:8000 as dynamodb endpoint )
							
If you want to change dynamodb endpoint, it means that you changed aigis configuration (docker-compose.yml),							
you need to change all endpoints in models like below:
							
https://github.com/TheDesignium/snowplow-api/blob/develop/models/car.js	

<pre>					
const documentClient = new AWS.DynamoDB.DocumentClient({							
  apiVersion: '2012-08-10',							
  region: 'ap-northeast-1',							
  endpoint: process.env.IS_OFFLINE ? 'http://localhost:`<b>XXXX</b>`' : undefined 							
});
</pre>
						
#### 3.3 Snowplow-Console (develop branch)

```
$ npm install
$ npm run serve
```

Local running port -> localhost:8080 ( this will try to connect to localhost:3000 as api endpoint )








