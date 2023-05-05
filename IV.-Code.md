This page covers a brief overview and description of the code. Here, we'll explore the directory structure and the fundamental ideas on which the code depends.

## Content

1. [Directory Structure](#directory-structure)
   1. [Common Project](#common-project)
   2. [Services](#services)
      1. [.Core](#core)
      2. [.Application](#application)
      3. [.Infrastructure](#infrastructure)
      4. [.Web](#web)
      5. [.Test and .IntegrationTest](#test-and-integrationtest)
2. [Interesting interactions](#interesting-interactions)
   1. [Event Dispatching with MediatR](#event-dispatching-with-mediatr)
   2. [Service Configuration](#service-configuration)

# Directory Structure

The core of the code is located in the `src` directory. The `src` directory contains the following subdirectories:

<image src="https://user-images.githubusercontent.com/52490308/235149575-489aa9b6-e0ca-49e0-97ee-63becd2c7399.png" width="300"/>

## Common Project
The first subdirectory in `src` is the Ecommerce.Common project. It contains a .NET solution with currently three projects.
The projects offer code that is mostly shared between multiple other projects in the application.
Each projects in the Common solution is a .NET Library that can be packed to a NuGet package.
These NuGet packages are then used in the other projects. The following list gives a brief overview of the projects in the Common solution:

- Ecommerce.Common.Core: Contains code for the DDD implementation for the core domain logic of each service.
- Ecommerce.Common.Kafka: Contains a wrapper for the Confluent.Kafka library that is used to communicate with Kafka.
- Ecommerce.Common.Web: Contains a configuration abstraction to simplify the configuration of the web projects.

These projects can be built and packed to NuGet packages by running the following command `dotnet pack -o {direcotry path}` in
the root of each project. Another way to build and pack teh solution are the GitHub Actions that are configured in the
`.github/workflows/publish-packages.yml` file. These actions can be triggered manually in the actions tab of the GitHub repository.
To use the packages reference the github package registry in the `NuGet.config` file of the project, like explained on the [Deployment page](https://github.com/fredyyy998/ecommerce/wiki/VI.-Deployment).

## Services

The second subdirectory in `src` is the Services directory. It contains a directory for each service in the application.
Each service is a .NET solution with multiple projects. The structure of each service results from the Clean Architecture patter.
The following image shows the structure of each service:

![image](https://user-images.githubusercontent.com/52490308/235149236-9c7d246b-0b60-463a-8167-f73889222b6b.png)


### .Core

The .Core project contains the domain model of the service. It is the core of the service and contains the business logic. It is developed with the DDD approach.

### .Application

The .Application project contains the application logic of the service. This layer manages the interaction between the .Core project .Infrastructure, and the .Web project.

### .Infrastructure

The .Infrastructure project contains the implementation of the database and the inter service communication.
It contains the implementation of the repositories and the Kafka consumer and producer.

### .Web

The .Web project contains the exposed API logic. It will handle exceptions and decided which HTTP status code to return.

### .Test and .IntegrationTest

The .Test and .IntegrationTest projects contain the Unit and Integrations Tests written in xUnit, for each service.

# Interesting interactions

## Event Dispatching with MediatR

DomainEvents are raised in the root entity of the aggregate. They are kept there until the aggregate is saved to the database.
The method `SaveChangesAsync` in the `DbContext` class of each service is overriden to dispatch the events to the MediatR. Then
the MediatR will look for a registered event handler, which will then publish the event to Kafka. The following images will display
that in the code:

CustomerRegistedEvent added at customer registration:


![image](https://user-images.githubusercontent.com/52490308/235167434-22a0c0e4-2e30-4be1-9ffc-33759914c505.png)


`SaveChangesAsync` override:
1. Entity (Customer) is saved to database
2. All domain events are extracted from all saved root entities in the transaction
3. All raised domain events are published to the mediater
![image](https://user-images.githubusercontent.com/52490308/235168548-2361e0a3-939e-4074-a76b-12767ecee383.png)

The `CustomerRegisteredEventHandler` published the event to kafka in the `Handle()` method
![image](https://user-images.githubusercontent.com/52490308/235169221-37d83162-fe2c-450b-9c79-afd55c810597.png)


## Service Configuration

Usually the service configuration is done in the `Program.cs` class of the .Web project. Since this can be a mess with multiple Services, Repositories, EventHandler, EventConsumer etc., this
is done it the Configuration directory found the the .Web project of each service. The installation of the services is done in the `DependencyInjection` class from the Common.Web NuGet package.
This class will look for all classes that implement the `IServiceInstaller` interface and call the `InstallServices` method. This way the configuration of the services can be split up
into different topics and therefore different ServiceInstaller classes. Then the `Program.cs` will only need to call ` builder.Services.InstallServices(configuration, Assembly.GetExecutingAssembly())`

Configuration of Account service:


![image](https://user-images.githubusercontent.com/52490308/235169711-a12b85df-851c-49ef-9031-f569b08b24b0.png)


`DependencyInjection` class, that collects all `IServiceInstallers` and executes the `InstallSercice()` method.
![image](https://user-images.githubusercontent.com/52490308/235170015-faf69fab-9d05-42ef-9aef-1f040d46cc29.png)

Implementation of the `IServiceInstaller`, with the example from the `ApplicationServices`.
![image](https://user-images.githubusercontent.com/52490308/236482179-40622f56-42cc-416d-b6b6-63260dee7022.png)



