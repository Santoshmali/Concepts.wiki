## S: Single Responsibility Principle (SRP)

There should be only one reason to change module code. This means that every class or similar structure, in code should have only one job to do. Everything in that class should be related to a single purpose. **Example Reading data from database class should be only having reading job not writing job** .


## O: Open closed Principle (OCP)

Principle says class should be open for extension and closed for modification. We should design our module/class in such a way that the new functionality can be added for **example virtual methods or inheritance** . It should be closed for modification means **it should not be modified until we find bug in code** .


## L: Liskov substitution Principle (LSP)

We should be able to use any derived class instead of a parent class that is **derived class must be substitutable for its base class** .

## I: Interface Segregation Principle (ISP)

* Clients should not be forced to depend on interfaces they do not use.
* Each interface should have a single responsibility or purpose. For example, instead of having a Worker interface with methods for both work() and eat(), you could have two interfaces: Workable with work() and Eatable with eat().



## D: Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.
