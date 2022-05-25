# Integration Tests

Integration tests **ensures** that an app's **components functions correctly at high level** which includes the app's supporting infrastructure **like** the **database, file system and network. **

ASP.NET core supports integration tests using a unit test framework with a **test web host** and an **in-memory test server** .

Integration tests evaluate app's component on broader level **_than_ unit tests.**



_" ## **Don't** write integration tests for every possible permutation of data and file access with databases and file systems. Regardless of how many places across an app interact with databases and file systems, **a focused set of read, write, update, and delete integration tests are usually capable of adequately testing database and file system components.** Use unit tests for routine tests of method logic that interact with these components. In unit tests, the use of infrastructure fakes/mocks result in faster test execution."_



https://docs.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-6.0