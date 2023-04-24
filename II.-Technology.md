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

Example:

Start everything except the Account service
`docker-compose up db zookeeper kafka web_inventory_service web_shopping_cart_service web_fulfillment_service`

Note:

There is no way to exclude one specific file from the compose startup.

## Postgres

PostgreSQL is a powerful, open source object-relational database. It offers data storage and scalability, with support for various programming languages and platforms.

In this project it is used in every service as data storage. To save performance in development there is only one postgres instances, with all databases, in the docker startup. For deployment it would be recommended to have own instance for each service. 

## Apache Kafka

## Microsoft  .net
