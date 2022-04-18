# Azure Functions

Azure Functions lets you develop serverless applications on Microsoft Azure. Azure Functions are a great solution for processing data, integrating systems, working with the internet-of-things (IoT), and building simple APIs and microservices. Consider Functions for tasks like image or order processing, file maintenance, or for any tasks that you want to run on a schedule. 

Azure Functions supports **triggers** , which are ways to **start execution of your code** , and **bindings** , which are ways to simplify **coding for** input and output data.


On any plan, a function app **requires** a general Azure **Storage account** , **which supports Azure Blob, Queue, Files, and Table storage** . This is because Functions relies on Azure Storage for operations such as managing triggers and logging function executions.


A **function app** provides an execution context in Azure in which your functions run. A function app is comprised of **one or more individual functions** that are managed, deployed, and scaled together.

**Triggers** are what cause a function to run. A trigger defines how a function is invoked and a function must have exactly one trigger.

**Binding** to a function is a way of declaratively connecting another resource to the function; bindings may be connected as input bindings, output bindings, or both. **Data from bindings** is provided to the function **as parameters** .

The **function.json** file defines the function's trigger, bindings, and other configuration settings. Every function **has one and only one trigger** . 


**Durable Functions** is an extension of Azure Functions that lets you write **stateful functions** in a serverless compute environment.


https://docs.microsoft.com/en-us/learn/paths/implement-azure-functions/

https://docs.microsoft.com/en-us/learn/modules/develop-azure-functions/

**Hosting Options:** https://docs.microsoft.com/en-us/learn/modules/explore-azure-functions/3-compare-azure-functions-hosting-options

**Durable-functions:** https://docs.microsoft.com/en-us/learn/modules/implement-durable-functions/2-durable-functions-overview



# Azure Functions vs Azure Logic Apps vs Azure WebJobs



# Azure Data Factory

