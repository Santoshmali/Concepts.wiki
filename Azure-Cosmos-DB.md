
## NoSQL database

NoSQL databases generally do not enforce relational constraints or put locks on data, making writes fast. They are also often designed for horizontally scale via sharding or partitioning, which allows them to maintain high-performance regardless of size.

While there are many NoSQL data models, four broad data model families are commonly used when modeling data in a NoSQL database:

* Documents
* Key-Value
* Graph
* Column Family

![https://github.com/Santoshmali/Concepts/blob/main/no_sql_datamodels.png](https://github.com/Santoshmali/Concepts/blob/main/no_sql_datamodels.png)


# Azure Cosmos DB

Azure Cosmos DB is a **fast** and **fully** managed **NoSQL database service** for modern app development. 

As a fast NoSQL database with a flexible API, Azure Cosmos DB SQL API is **well suited for high-performance applications** with global ambition. Speed and flexibility makes Azure **Cosmos DB SQL API great for** **_web, retail, IoT, gaming, and mobile applications_** that require flexibility, low response time, and transactions at massive volume or velocity.

An Azure Cosmos DB SQL API account is composed of a basic hierarchy of resources that include:

* An account
* One or more databases
* One or more containers
* Many items

![https://github.com/Santoshmali/Concepts/blob/main/cosmos_db_resources.png](https://github.com/Santoshmali/Concepts/blob/main/cosmos_db_resources.png)

https://azure.microsoft.com/en-us/services/cosmos-db/developer-resources

https://azure.microsoft.com/en-us/services/cosmos-db/#overview

https://docs.microsoft.com/en-us/learn/modules/introduction-to-azure-cosmos-db-sql-api/3-how-does-work

https://docs.microsoft.com/en-us/azure/cosmos-db/partitioning-overview

https://docs.microsoft.com/en-us/learn/modules/try-azure-cosmos-db-sql-api/2-explore-resources

https://docs.microsoft.com/en-us/azure/cosmos-db/

**LAB** 

https://docs.microsoft.com/en-us/learn/modules/try-azure-cosmos-db-sql-api/4-exercise-create-account

https://docs.microsoft.com/en-us/learn/modules/use-azure-cosmos-db-sql-api-sdk/7-exercise-connect-to

https://docs.microsoft.com/en-us/learn/modules/configure-azure-cosmos-db-sql-api-sdk/2-enable-offline-development

https://docs.microsoft.com/en-us/azure/cosmos-db/sql/sql-api-dotnet-application

**Sample Code**

https://github.com/Azure/azure-cosmos-dotnet-v3/tree/master/Microsoft.Azure.Cosmos.Samples


Microsoft.Azure.Cosmos.CosmosClient dbClient = new Microsoft.Azure.Cosmos.CosmosClient(account, key);

this._container = dbClient.GetContainer(databaseName, containerName);
        
//Add
await this._container.CreateItemAsync<Item>(item, new PartitionKey(item.Id));
        
//Delete
await this._container.DeleteItemAsync<Item>(id, new PartitionKey(id));
        
//Get
await this._container.ReadItemAsync<Item>(id, new PartitionKey(id));
        
//Update
this._container.UpsertItemAsync<Item>(item, new PartitionKey(id));
