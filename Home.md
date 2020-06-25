# Introduction

Eddy AutoML is an automated machine learning platform for streaming data. 

The field of automated machine learning (AutoML) researches tools that try to find the best ML algorithm and parameters for a dataset with minimal user input and ML knowledge. Performing AutoML on streaming data rather than batch data introduces new challenges such as data drift, online algorithm selection, online meta-feature extraction, etc. Eddy AutoML provides an easy way to create, deploy and monitor ML jobs for streaming data using a user interface. The following screenshot shows how the metrics for a job look after deployment.

![Eddy AutoML Job](https://i.imgur.com/YwWoH8s.png)

Using streaming data represents a continuously growing trend in developing platforms architectures. Patterns such as Pub/Sub and Lambda architectures are now widely adopted and easier to deploy. Brokers such as Apache Kafka are the core of such architectures and ensure communication between all the (micro-)services involved.

Despite these developments, machine learning (ML) tools still lack compatibility with streaming data architectures and tools. The workarounds usually adopted by the industry is to store parts of the stream in a database and perform batch (also known as offline) ML on that data. This approach has a series of shortcomings such as concept drift over time, complicated architecture and model management. An alternative for this is to perform ML in an online fashion, directly using the data stream for training, testing and prediction. 

Automated Machine Learning (AutoML) techniques aim to automate and optimize the process of ML algorithm selection and parameter optimization. However, all state-of-the-art AutoML tools are designed to work on batch data because they usually use statistical properties of the underlying data distribution in order to select which ML algorithm and parameters to use. 

The result of this project consists of a free and open-source AutoML platform that can be deployed on any Kubernetes cluster both on public cloud (AWS, Google Cloud, Azure, etc.) or on-premises. It aims to be compatible with both existing Kafka clusters deployed as part of other architectures and new clusters deployed together with the platform. The goal of the application is to provide a UI that can help developers, engineers and researchers to easily deploy ML jobs with minimal knowledge of ML.

# Eddy AutoML UI

Repository: https://github.com/EddyAnalytics/eddy-automl-ui

Docker Image: https://hub.docker.com/repository/docker/eddyanalytics/eddy-automl-ui

The UI service is a single page application written in Vue.js. It solely uses the Apollo GraphQL client to communicate with other services which are the Kafka GraphQL bridge and the backend service. It uses WebSockets and GraphQL subscriptions to communicate the Kafka GraphQL bridge in order to get available Kafka topics for data streaming and real-time machine learning statistics to use in a AutoML Job interface. Authentication and meta-information about the job are also done through GraphQL by communicating with the backend service.

# Eddy AutoML Backend 

Repository: https://github.com/EddyAnalytics/eddy-automl-backend

Docker Image: https://hub.docker.com/repository/docker/eddyanalytics/eddy-automl-backend

## Purpose & Origin
The backend service is an open-source component that has been developed for a university project by master students of the University of Twente. It is written in the Django web framework and provides two main functions in the project:
1. Provide user authentication and access control to AutoML jobs.
1. Provide CRUD operations for AutoML jobs.

## CI/CD system
The backend service uses Github actions for CI/CD. This includes automatic Docker image building and pushing to DockerHub. For static analysis, the project uses webhooks to external tools such as BetterCodeHub, Codacy and CodeFactor to perform static analysis. These tools can provide extensive analysis result throughout their own dashboards which is useful for development.

In the future, it is planned to include dynamic testing through a Django unit test suite. This suite should then be executed through Github actions.

## Workflow
To ensure good version control, the project works with feature branches. For every bug, desired feature or improvement, an issue should be created. Issues come with issue numbers. A commit or series of commits that will solve an issue should be committed to a branch which name matches the issue number. Once such a branch is in place, a pull request can be created to the master branch that will close the issue if it's accepted by the code reviewer.
