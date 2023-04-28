# Architecture

This page will cover a overview of the architecture of the project. The architecture is based on the microservice architecture pattern.


1. [Overview](#Overview)
2. [Service internal architecture](#Service-internal-architecture)

# Overview

For an easy overview of the project architecture, the C4 model is used. The C4 model is a hierarchical way to describe the architecture of a software system. It is based on a set of diagrams, each one describing a different level of abstraction. The C4 model is composed of four levels:
System Context, Container, Component and Code. [More about the C4 model](https://c4model.com/)

The following C4 model diagrams were created from the functional requirements of the project. That are described in the [Features and Functionality](I.-Features-and-Functionality) section of the documentation.

## System Context

![image](https://user-images.githubusercontent.com/52490308/234949911-0444e7cb-ffe9-474f-8cad-4e93285910e0.png)

## System

![image](https://user-images.githubusercontent.com/52490308/234950186-be5b2ab0-9d42-4387-8f32-a95f91279906.png)

## System Components

![image](https://user-images.githubusercontent.com/52490308/234951024-4a3aaa32-eef1-47cc-ad37-86e200529975.png)

### Account Service

![image](https://user-images.githubusercontent.com/52490308/234950306-c6250f41-4255-4882-a94a-179208a13be9.png)

### Inventory Service

![image](https://user-images.githubusercontent.com/52490308/234950531-9eb077c4-7367-4aff-a95b-53718643a4d2.png)

### Shopping Cart Service

![image](https://user-images.githubusercontent.com/52490308/234950693-c17cb8a8-adcc-4c8a-8ad6-d6e1b9f92804.png)

### Fulfillment Service

![image](https://user-images.githubusercontent.com/52490308/234902458-e1f232f5-16bb-4f73-9937-18aa5715cebe.png)

As already described in the [Features and Functionality](I.-Features-and-Functionality) section, the external systems payment and logistics where simplified.

![image](https://user-images.githubusercontent.com/52490308/234906604-78e673a3-5a6e-47fa-a0ae-66a415b22569.png)

# Service internal architecture

The internal architecture of all four services is following the same patter, the Clean Architecture pattern, also known as Hexagonal or Onion Architecture. This pattern is based on the separation of concerns principle, which means that the code is separated into layers, each one with a specific responsibility.

![image](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/media/image5-7.png)
[Image source](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

[More about the pattern and .net implementation](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

For example on the following image, we can see the layers and the core components of the Account Service:
![C4-E-Commerce-Page-2](https://user-images.githubusercontent.com/52490308/234962268-0705d3d7-cc8d-4107-a2cf-b7dc279be7cf.jpg)

On the above image each box or layer has its own project. All projects of a service are grouped in a Solution. With this approach
we can identify the responsibilities of each layer and also its made sure that the dependency inversion principle must be followed.
In .net we can only reference projects uni-directionally, so we can't have a domain class use a application class or infrastructure class by mistake.\n
Each service in this project follows this pattern. 
