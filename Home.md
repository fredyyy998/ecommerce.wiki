# Welcome to the ecommerce wiki!

E-Commerce Project based on microservice architecture build with .net

# Getting Started

Run `docker-compose up` in the project root to start the docker container providing a postgres database and the infrastructure for Apache Kafka.

The services share code via the Common project. Currently that is provided locally as a nuget package. To do that follow these steps:

1. Pack the project with `dotnet pack -o {direcotry path}`
2. Reference the local package directory

# Explore

- [[Features and Functionality|Features-and-Functionality]]
- [[Technology|Technology]]
- [[Architecture|Architecture]]
- [[Testing|Testing]]
- [[Deployment|Deployment]]

