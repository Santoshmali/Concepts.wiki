* Node.JS + TypeScript ecosystem
* Angular front-end framework will be an add-on.
* knowledge of best practices, code architectural patterns (Domain Driven Design, Hexagonal Architecture, Model View Controller, etc) and code design principles and patterns (SOLID principles, Observer pattern, Object Relational Mapping, Factory Pattern, Repository Pattern, etc), with demonstrated ability to properly apply them as needed
* understanding of large scale software systems
* experience building REST APIs and understands the particularities of building API-first web applications
* communication skills, both oral and written
* understanding of Software Development Life Cycle stages and best practices around each stage
* understanding of automated testing

### Automated testing:
To ensure quality and reliability of code we use test cases. 

* **Regression Testing**: Automated tests can easily check if new changes have broken existing functionality.
* **Continuous Integration/Continuous Deployment (CI/CD)**: Automated tests are integral to CI/CD pipelines, ensuring that code is tested before it is deployed.

### Tools for Automated Testing in C#

* **Unit Testing Frameworks**: NUnit, xUnit, MSTest
* **Mocking Frameworks**: Moq, NSubstitute
* **Code Coverage Tools**: Visual Studio Code Coverage, Coverlet
* **UI Testing Frameworks**: Selenium
* **Continuous Integration/Continuous Deployment Tools**: Azure DevOps, GitHub Actions, Jenkins

------------------

**Software Development Life Cycle (SDLC)**: is a systematic process used in software development to ensure the delivery of high-quality software. 

* **Planning**: Define the scope, resources, timeline, and objectives of the project.
* **Analysis**: Analyze requirements and establish detailed specifications.
* **Design**: Design the architecture and components of the software based on requirements.
* **Implementation (Development)**: Write and test the code according to the design specifications.
* **Testing**: Verify that the software meets the requirements and is free of defects.
* **Deployment**: Release the software to the production environment and make it available to users.
* **Maintenance**: Provide ongoing support and updates to ensure the software remains functional and relevant.
* **Scrum is one way to implement Agile principles**

--------

**REST (Representational State Transfer)** is an architectural style for designing networked applications, particularly web services.

* **Statelessness**: Each request is independent and contains all necessary information.

* **Client-Server Architecture**: Separation of client and server roles.

* **Uniform Interface**: Consistent use of HTTP methods and resource identification.

* **Layered System**: Use of intermediary layers to enhance scalability and security.

* **Cacheability**: Responses can be cached to improve performance.

----------

**Large scale software systems**: involves addressing a range of challenges in that include scalability, maintainability, reliability, and performance.

* **Microservice Architecture**: Easier to scale, allows to use different technologies within the same application.
* **Modular Monolith**: Easier to manage than microservices.
* **Distributed Systems**: Spreading  system across multiple servers, high availability, can handle large amount of traffic.
* **Event-Driven Architecture**: Designing the system to respond to events asynchronously, decouples services, improves responsiveness, better suited for real-time applications.
* **Scaling technique**s: Horizontal scaling, vertical scaling, Caching, Sharding, 
* **API Management and Versioning**:
* **Continuous Integration/Continuous Deployment (CI/CD)**:
* **Observability and Monitoring: Logging, Metrics, Tracing**:
* **Security Practices**: Authentication and Authorization, Encryption, Auditing.
* **Fault Tolerance and Resilience**: Circuit breaker, Retries with Exponential Backoff, Failover Strategies.
* **DevOps and Automation**: Infrastructure as code, Configuration Management, Containerization.
* **Data management and Consistency**: 
* **Load Testing and performance optimization**: JMeter, 

------

https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures

**Domain Driven Design**: It Emphasizes the importance of the business domain in design, idea is to create a model of domain.

* **Define the domain**:
* **Create the domain model**:
* **Define the bounded contexts**: The bounded context is a subdomain that has a clear boundary and a consistent meaning
* **Design the aggregates**: The aggregate is a cluster of domain objects that are treated as a unit for data changes and transactions. 
* **Implement the domain services**: The domain service is a class or a function that performs a domain operation that does not belong to any entity or value object. 

**Hexagonal architecture**, also known as ports and adapters architecture. 
* At the core of hexagonal architecture lies an essential principle: isolating the application’s business logic.
* It is built on the fundamental idea that applications should be driven by both users and programs, batch scripts, or automated tests.

* **MVC architecture** is based on separating components into three distinct layers: the model (which manages data and business logic), the view (which handles the user interface), and the controller (which acts as an intermediary between the model and the view). 
* Hexagonal architecture, on the other hand, focuses on separating business logic from the rest of the application.
* Clean Architecture can be used to structure an entire application, while hexagonal architecture can be used to specifically isolate business logic.

-------------

**Observer pattern**: 
* This pattern is useful when a change in one object (the subject) should be reflected in other dependent objects (observers), without the subject needing to know the specifics of the observers.
* In C#, the Observer pattern can be implemented using events and delegates

**Factory Pattern**:
* is a creational design pattern that provides a way to create objects without specifying the exact class of object that will be created. 
* It is particularly useful when the creation process of an object is complex or involves multiple steps, or when you want to provide a layer of abstraction to hide the instantiation details.
* By using the Factory Pattern, you can separate the object creation logic from the client code. 

**Repository Pattern**:
* is a design pattern that provides a way to encapsulate the logic required to access data sources, such as databases or web services.

