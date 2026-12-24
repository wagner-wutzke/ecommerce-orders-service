# microservice-ecommerce-orders

## Introduction
This is a Spring Boot microservice project for the **eCommerce Orders Backend Service**.\
The service offers RESTful endpoints for incoming CRUD operations from the outside.\
It "talks" internally with other eCommerce services via event-driven async communication 
using a Kafka broker.

Since this is an educational / portfolio project, it doesn't implement any kind of authentication.\
The project is meant to run exclusively on a local environment.

## Project goals
1. Show in practice **event-driven communication** between microservices.
2. Show in practice the **Single-Database-per-Service** pattern with data replication among multiple microservices.
3. Show in practice the **Choreography based SAGA** pattern in action with multiple microservices.
4. ~~Show in practice the Idempotence aspect of operations on event-driven microservices.~~ (TO BE DONE)
5. ~~Show in practice the Retry mechanism + Dead-Letter-Queue for failing operations on event-driven microservices.~~ (TO BE DONE)
6. Show in practice the **Circuit Breaker pattern** in the Payment Service.
7. Show in practice the **Rate Limiter pattern** in the Payment Service.
8. Show in practice how to Dockerize a whole Application stack and run it with `docker compose`.

## Running with Docker
In order to create a docker image and run it locally, execute the following commands:
```
mvn package -DskipTests
```
```
docker build -t orders-service:local .
```
```
docker network create ecommerce-net
```
```
docker run --rm --name orders-service \
  --network ecommerce-net \
  -e KAFKA_BOOTSTRAP_SERVERS=kafka:9092 \
  -p 9000:9000 \
  orders-service:local
```
Please be aware of the port being used in the docker command (9000) and the one configured in the 
[application.yml](src/main/resources/application.yml) file within the source code. They must be the same.


