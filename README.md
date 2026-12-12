# MicroServicesDeployment

## Overview
This project shows how Docker Compose deploys both Catalog and Order microservices.

## Services

**Catalog Service**
- Port: 8081
- Docker image: `ghcr.io/nandita010/cicd1-catalog-service1:lab8`
- Uses an H2 database with a persistent volume.

**Order Service**
- Port: 8082
- Docker image: `ghcr.io/nandita010/cicd1-order-service-lab1:lab8`
- Uses OpenFeign to communicate with Catalog.

## How to Run
To start the application use:
docker compose -f compose-deploy.yaml up -d

To stop the application use:
docker compose -f compose-deploy.yaml down

## Swagger URLs
- Catalog: http://localhost:8081/swagger-ui/index.html
- Order: http://localhost:8082/swagger-ui/index.html

## Lab Questions

**1. Why does the workflow run Maven before building the Docker image?**
Maven is essential here since it builds the whole repository and then create a JAR file
in which it turns into an image with 
the help of Docker which turns it into packages

**2. Why can the deployment repository run the application without source code?**
Deployment repository runs the application without the source code because docker compose only need to download the 
images from docker images which already contains the source code and only need to run it making it easier.


**3. Why does Order use catalog rather than localhost?**
The containers from both repo use a docker network. 
Catalog name can be used by Order to find catalog container and the same vice versa.

## Database Persistence
Volume stores the Catalog database. This database stores data as long as the volume is not deleted and can store 
even when containers come to a stop

