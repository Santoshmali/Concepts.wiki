# MFE Platform

**Architecture style**: Micro Services

![alt](https://github.com/Santoshmali/Concepts/blob/main/taxx.drawio.png)

- C# .NET 8/10
- Azure Cosmos DB, Mongo API, No SQL API
- Microsoft Entra, FrontDoor, Service Bus, KeyVault, App Configuration, App Service, Storage Account, APIM, App Insights


# Assets Processing

**Architecture style**: N-Layered

![https://github.com/Santoshmali/Concepts/blob/main/estate.png](https://github.com/Santoshmali/Concepts/blob/main/estate.png)

***

# Document Processing

**Architecture style**: Microservices

![documentprocessing drawio](https://user-images.githubusercontent.com/1880347/212711697-d71a9218-5d9f-464e-b6b2-1f75a8796130.png)

***

# Assets Balancing

**Architecture style**: N-Tier

![fanout drawio](https://user-images.githubusercontent.com/1880347/212711587-8bcf6736-faa8-40b6-b480-9a8665275aeb.png)




# Messages Processing

**Architecture style**: Microservices


![New Message Flow  drawio](https://user-images.githubusercontent.com/1880347/212709789-b9c2623b-09ad-493a-9f83-85e09ebca6fa.png)


https://app.diagrams.net/

# Multiple applications
This architecture uses a single topic to broadcast messages and subscriptions with filters to route messages to each application’s queue. Azure Functions then process messages independently. This keeps the system clean, scalable, and easy to manage.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f3d20ee3-77b9-412e-b2a7-ceb0097df6a1" />


