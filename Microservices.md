### Before writing any code, you need a **bird's eye view** of the system that you are creating.

***


[https://docs.microsoft.com/en-us/azure/architecture/microservices/](https://docs.microsoft.com/en-us/azure/architecture/microservices/)

![https://github.com/Santoshmali/Concepts/blob/main/microservices1.png](https://github.com/Santoshmali/Concepts/blob/main/microservices1.png)

* Microservices are small, independent, and loosely coupled. A single small team of developers can write and maintain a service.

* Each service is a separate codebase, which can be managed by a small development team.

* Services can be deployed independently. A team can update an existing service without rebuilding and redeploying the entire application.

**Management/orchestration**. This component is responsible for placing services on nodes, identifying failures, rebalancing services across nodes, and so forth. Typically this component is an off-the-shelf technology such as Kubernetes, rather than something custom built.

**API Gateway**. The API gateway is the entry point for clients. Instead of calling services directly, clients call the API gateway, which forwards the call to the appropriate services on the back end.

***


[https://docs.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication](https://docs.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication)

![https://github.com/Santoshmali/Concepts/blob/main/interservice_communication.png](https://github.com/Santoshmali/Concepts/blob/main/interservice_communication.png)

[NServiceBus](https://docs.particular.net/tutorials/quickstart/)

[https://docs.microsoft.com/en-us/azure/architecture/microservices/](https://docs.microsoft.com/en-us/azure/architecture/microservices/)

[mslearn-microservices-architecture](https://github.com/MicrosoftDocs/mslearn-microservices-architecture)

[https://docs.microsoft.com/en-us/learn/modules/microservices-architecture/1-introduction](https://docs.microsoft.com/en-us/learn/modules/microservices-architecture/1-introduction)

https://github.com/Azure-Samples/saga-orchestration-serverless

https://learn.microsoft.com/en-us/dotnet/architecture/cloud-native/distributed-data

https://learn.microsoft.com/en-us/dotnet/architecture/cloud-native/introduction

https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/model-partition-example

