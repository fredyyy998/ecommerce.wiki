# Architecture

1. Overview
2. API
3. Database
4. EventBus - Apache Kafka
5. Service internal architecture


# Overview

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

![image](https://user-images.githubusercontent.com/52490308/234906604-78e673a3-5a6e-47fa-a0ae-66a415b22569.png)

# Database

There are four postgreSQL Server databases, but they are all deployed to a single container, to keep memory requirements as low as possible. This is not a recommended approach for production deployment, where it is better to use four individual servers to keep availibility as hight as possible.