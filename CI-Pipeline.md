CI pipeline is an automated workflow to ensure that software is always in a working state. An event like opening a pull request cause a pipeline to run. The pipeline consists of an automated build process and a suite of automated tests (See [Build and Test](https://github.com/privacy-scaling-explorations/maci/wiki/Build-and-Test) for more detail).

![cicd-maci drawio-7](https://user-images.githubusercontent.com/1610146/183386480-e56d9e73-b7f0-4ea2-9756-33fd37f09462.png)


## Pipeline Triggers

## Pull Request(PR)

PR pipeline ensures that code changes introduced by the PR is a working state. When pull request has created (or updated), it triggers PR pipeline.

a reviewer of pull request ~ if code changes introduced by pull request 

![cicd-maci drawio-5](https://user-images.githubusercontent.com/1610146/183312340-21a75cb1-dd94-4ac2-a153-1d638bdb690f.png)



## Nightly

![cicd-maci drawio-6](https://user-images.githubusercontent.com/1610146/183312367-b90c45a0-9221-45a5-8865-80edff381c6e.png)


