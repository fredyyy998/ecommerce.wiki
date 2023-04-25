# Used Technology

Find a short introduction which software was used, how and why.

1. [Docker](#Docker)
2. [Postgres](#Postgres)
3. [Apache Kafka](#Apache-Kafka)
4. [Microsoft .net](#Microsoft--net)

---

## Docker

Docker is a platform for creating, and running applications in containers. Containers are lightweight, portable, and isolated environments that can run on any system that supports Docker. Further information can be found [here](https://www.docker.com/).

In this projcect docker is used mainly to provide the infrastructure. But it can also be used to start the complete applicaiton i a containerized environment.

## Docker in Development

For development it is recomended to start atleast the infrastructure container (zookeeper, kafka and db). The infrastructure container can be started with `docker-compose -f docker.-compose.infrastucture.yml up`. Furhter the services which are not actively being worked on can be started. Therefore run `docker.compose up <container service names to start>` and append all services that should be started. The services which are worked can then be started via the CLI or the IDE.

Example:\
Start everything except the Account service
`docker-compose up db zookeeper kafka web_inventory_service web_shopping_cart_service web_fulfillment_service`

Note:\
There is no way to exclude one specific file from the compose startup.

## Postgres

PostgreSQL is a powerful, open source object-relational database. It offers data storage and scalability, with support for various programming languages and platforms.

Postgres is used as data store in all services in this project. The shopping cart service could benefit from an in-memory caching optimized database like Redis Cashe or Couchebase. Due to the shopping cart data sets limited lifespan (they are deleted 30 minutes after last update), this might be an option. It would also result in faster reads and writes. This is not implemented for reasons of simplicity, but it may be an option for the future.


There is only one postgres instance, complete with all databases, in the docker startup to improve performance in development.Each service should have its own instance during deployment to increase their independence and decouple.

The postgres instance that is started with `docker-compose up` or `docker-compose up db` creates the following login credentials:\
User: postgres\
Password postgres

After running the migrations of each service like explaned in the getting started section the following database should be created:
- AccountDev
- InventoryDev
- OrderDev
- ShoppingCartDev

## Apache Kafka

## Microsoft .net
