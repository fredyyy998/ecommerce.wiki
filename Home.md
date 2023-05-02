# Welcome to the ecommerce wiki!

E-Commerce Project based on microservice architecture build with [Microsfot .net](https://dotnet.microsoft.com/en-us/). In this wiki, we will explore some further aspects of the project, like infrastructure, architecture and general scope of functionality.

The main sections of the wiki can always be accessed from the sidebar on the right side.

# Getting Started

The project was build with dotnet version 6.0.16, its recommended to use that verssion.

1. [Install Docker](https://docs.docker.com/get-docker/)
2. [Install DotNet CLI](https://learn.microsoft.com/de-de/dotnet/core/tools/)
3. Reference the Common Nuget Package of the Project in the NuGet.Config. [How to add a new source to the NuGet.Config](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-nuget-add-source). Either do:

   1. Add the github nuget repository https://nuget.pkg.github.com/fredyyy998/index.json in your NuGet.Config
   2. Authenticate at the github repository [furhter informations](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-with-a-personal-access-token)

   or

   1. Build the package by yourself and pack the project with `dotnet pack -o {direcotry path}`
   2. Reference the local package directory in your NuGet.Config

A more detailed description can be found at the Deployment section of the wiki [here](https://github.com/fredyyy998/ecommerce/wiki/VI.-Deployment#nuget-packages).

4. Setup the database (this hopefully wont be necessary soon)
   1. [Install DotNet EF Core Tools](https://learn.microsoft.com/en-us/ef/core/get-started/overview/install)
   2. Run `docker-compose up -f docker-compose.infrastructure.yml up` to start the infrastructure separately.
   3. Go into each service Web project (e.g `cd src/Services/Account/Account.Web`)
   4. Run `dotnet ef database update`
   5. Repeat step 3 and 4 for each service
   6. Run `docker-compose down`

4. Run `docker-compose up` in the project root to start the docker container providing a postgres database, the infrastructure for Apache Kafka and each web service in a seperate container.

5. When each container is running the services should be accessible:
   - Inventory: http://localhost:8080
   - Account: http://localhost:8081
   - ShoppingCart: http://localhost:8082
   - Fulfillment: http://localhost:8083

Notes:
- Each service has a swagger.json that is accessible via ``<serviceUrl>/swagger/index.html``
- A admin user is created by default with the following credentials:
  - Email: ecommerce@admin.de
  - Password: !abc123?
- A customer user can be created via the Account service.


# Explore

- [[Features and Functionality|I.-Features-and-Functionality]]
- [[Technology|II.-Technology]]
- [[Architecture|III.-Architecture]]
- [[Code|IV.-Code]]
- [[Testing|V.-Testing]]
- [[Deployment|VI.-Deployment]]
- [[Future Ideas|VII.-Future-Ideas]]
- [[Known Issues|VIII.-Known-Issues]]

