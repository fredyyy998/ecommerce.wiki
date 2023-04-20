# Welcome to the ecommerce wiki!

E-Commerce Project based on microservice architecture build with [Microsfot .net](https://dotnet.microsoft.com/en-us/). In this wiki, we will explore some furhter aspects of the project, like infrastucture, architecture and general scope of functionallity.

The main sections of the wiki can always be accessed from the sidebar on the right side.

# Getting Started

1. [Install Docker](https://docs.docker.com/get-docker/)
2. Reference the Common Nuget Package of the Project in the NuGet.Config. How to add a new source to the NuGet.Config (https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-nuget-add-source). Either do:

   1. Add the github nuget repository https://nuget.pkg.github.com/fredyyy998/index.json in your NuGet.Config

   or

   1. Build the package by yourself and pack the project with `dotnet pack -o {direcotry path}`
   2. Reference the local package directory in your NuGet.Config

3. Run `docker-compose up` in the project root to start the docker container providing a postgres database, the infrastructure for Apache Kafka and each web service in a seperate container.

4. When each container is running the services should be accessible:
   - Inventory: http://localhost:8080
   - Account: http://localhost:8081
   - ShoppingCart: http://localhost:8082
   - Fulfillment: http://localhost:8083

Note: Each service has a swagger.json that is accessible via ``<serviceUrl>/swagger/index.html``
# Explore

- [[Features and Functionality|Features-and-Functionality]]
- [[Technology|Technology]]
- [[Architecture|Architecture]]
- [[Testing|Testing]]
- [[Deployment|Deployment]]

