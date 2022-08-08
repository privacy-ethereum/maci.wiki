CI pipeline is an automated workflow to ensure that software is always in a working state. An event like opening a pull request cause a pipeline to run. The pipeline consists of an automated build process and a suite of automated tests (See [Build and Test](https://github.com/privacy-scaling-explorations/maci/wiki/Build-and-Test) for more detail).

![cicd-maci drawio-8](https://user-images.githubusercontent.com/1610146/183387474-33857243-d1f0-465a-8389-69dd71b5db04.png)


## Pipeline Triggers

### Pull Request(PR)

When pull request has created (or updated), it triggers PR pipeline. It gives the reviewer confidence that the software works as expected with the introduced code change from the pull request.

![cicd-maci drawio-5](https://user-images.githubusercontent.com/1610146/183312340-21a75cb1-dd94-4ac2-a153-1d638bdb690f.png)

### Nightly

![cicd-maci drawio-6](https://user-images.githubusercontent.com/1610146/183312367-b90c45a0-9221-45a5-8865-80edff381c6e.png)


