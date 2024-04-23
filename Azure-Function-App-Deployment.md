

                     +-------------------+
                     | Azure Container  |          +------------------+
                     | Registry (ACR)   | <------> | Docker Container |
                     +-------------------+   Push   |       Image      |
                                                 |                  |
                                                 +------------------+
                                                          |
                                                          v
                     +-------------------+               +------------------+
                     | Azure Function   |   Deploy      | Azure Function   |
                     | App               | <-----------> | (Running as      |
                     +-------------------+   Container   | Docker Container |
                                                          +------------------+

* Your application source code, along with a Dockerfile, resides on your development machine.
* You use the Dockerfile to build a Docker container image. (in pipeline you can use task "Docker@2" https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/docker-v2?view=azure-pipelines&tabs=yaml )
* You then push this image to Azure Container Registry. ("Docker@2")
* Once the image is in ACR, you can deploy it to Azure Function App.  ("AzureFunctionAppContainer@1" https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/azure-function-app-container-v1?view=azure-pipelines)
* Azure Function App then pulls the Docker image from ACR and runs it as a container.

