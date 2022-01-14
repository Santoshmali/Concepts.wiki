[https://docs.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-6.0&tabs=windows](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-6.0&tabs=windows)

**Middleware**: 
The request handling pipeline is composed as a series of middleware components. Each component performs operations on an HttpContext and either invokes the next middleware in the pipeline or terminates the request.


![https://github.com/Santoshmali/Concepts/blob/main/middleware.png](https://github.com/Santoshmali/Concepts/blob/main/middleware.png)

https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0

**HOST**:
Host.CreateDefaultBuilder() configures a set of default options, like
* Use Kestrel as the web server and enable IIS integration
* Middleware components
* Logging
* Dependency injection (DI) services

**Web Server**:
An ASP.NET Core app runs with an **in-process HTTP server** implementation. **Kestrel server is the default**, cross-platform HTTP server implementation.
