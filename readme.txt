This pipeline is a GitLab CI/CD workflow that builds a Docker image from the source code on every commit.
It runs basic tests to validate the application before deployment. After successful validation, the image is pushed to Azure Container Registry using a Service Principal.
The pipeline then updates the Azure Container App with the new image version. Finally, it cleans up old images and keeps only the latest build in the registr
We will need to add environment variables as well for pipeline.
