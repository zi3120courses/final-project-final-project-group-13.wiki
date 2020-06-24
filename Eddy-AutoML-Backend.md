Repository: https://github.com/EddyAnalytics/eddy-automl-backend

Docker Image: https://hub.docker.com/repository/docker/eddyanalytics/eddy-automl-backend

# Purpose & Origin
The backend service is an opensource component that has been developed for a university project by master students of the University of Twente. It is written in the Django web framework and provides two main functions in the project:
1. Provide user authentication and access control to AutoML jobs.
1. Provide CRUD operations for AutoML jobs.

# CI/CD system
The backend service uses Github actions for CI/CD. This includes automatic Docker image building and pushing to DockerHub. For static analysis, the project uses webhooks to external tools such as BetterCodeHub, Codacy and CodeFactor to perform static analysis. These tools can provide extensive analysis result throughout their own dashboards which is useful for development.

In the future, it is planned to include dynamic testing through a Django unit test suite. This suite should then be executed through Github actions.

# Workflow
To ensure good version control, the project works with feature branches. For every bug, desired feature or improvement, an issue should be created. Issues come with issue numbers. A commit or series of commits that will solve an issue should be committed to a branch which name matches the issue number. Once such a branch is in place, a pull request can be created to the master branch that will close the issue if it's accepted by the code reviewer.