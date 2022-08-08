CI pipeline is an automated workflow to ensure that software is always in a working state. An event like opening a pull request cause a pipeline to run. The pipeline consists of an automated build process and a suite of automated tests (See [Build and Test](https://github.com/privacy-scaling-explorations/maci/wiki/Build-and-Test) for more detail).

![cicd-maci drawio-8](https://user-images.githubusercontent.com/1610146/183387474-33857243-d1f0-465a-8389-69dd71b5db04.png)


## Pipeline Triggers

### Pull Request(PR)

When pull request has created (or updated), it triggers PR pipeline. It gives the reviewer confidence that the software works as expected with the introduced code change from the pull request.

![cicd-maci drawio-9](https://user-images.githubusercontent.com/1610146/183391880-d3a20f29-2708-4d72-988d-4781c0396e48.png)


### Nightly

Nightly build runs every midnight. It is to ensure that all required dependencies are present, and to show no bugs have been introduced.

![cicd-maci drawio-10](https://user-images.githubusercontent.com/1610146/183391979-f919a4aa-f12c-4abc-9259-9a392e5908f4.png)


