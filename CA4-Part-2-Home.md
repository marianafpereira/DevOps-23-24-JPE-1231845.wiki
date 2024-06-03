# Welcome to the wiki home for Class Assignment 4 (CA4) Part 2!

This section focuses on the practical application of containerization and orchestration using Docker and Kubernetes. The primary goal is to Dockerize a Gradle-based Spring application and an H2 database, ensuring a consistent development environment across different systems.

In this section, we explore the application of Docker and Kubernetes in two distinct methodologies for building the Docker image:

1. Building the Spring application and the H2 database inside the Dockerfile.
2. Building the Spring application and the H2 database on the host machine and copying the JAR file into the Dockerfile.

This approach ensures a consistent development environment across different systems, isolating all functionalities and dependencies from the host systems. The use of Docker, a platform that simplifies the process of managing application processes in containers, provides additional benefits such as improved performance, strong isolation between containers, and compatibility with various systems.

The report documents the process of setting up the Docker images, configuring necessary development tools, and running the Spring application and the H2 database. It also details the steps to set up and configure Docker images, and how to publish them on Docker Hub.

By offering two distinct methodologies for building the Docker image, this section provides a comprehensive guide to setting up a Dockerized Spring application and an H2 database, catering to different system requirements and preferences.

## Introduction to Docker and Kubernetes 📚
Docker is an open-source platform that simplifies the process of managing application processes in containers. It allows developers to package an application with all of its dependencies into a standardized unit for software development. Docker achieves this by automating the deployment of applications inside lightweight containers.

Kubernetes is an open-source platform designed to automate the deployment, scaling, and management of containerized applications. It operates based on a declarative model, meaning we define the desired state for our applications, and Kubernetes takes care of ensuring that the system matches this state.

## Additional Resources 📚
For more detailed information and resources related to CA4 Part 2, please refer to the following links:

- [Wiki Home](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA4-Part-2-Home)
- [Glossary](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Glossary-CA4-PART-2)
- [Project Images](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Project-Images-For-CA4-Part2)

## Objectives of CA4 Part 2 📍
CA4 Part 2 aims to:

- Explore the application of containerization using Docker.
- Dockerize a Gradle-based Spring application and an H2 database.
- Document the process of setting up Docker images, configuring necessary development tools, and running the Spring application and the H2 database.
- Explore the application of orchestration using Kubernetes.

## Docker and Kubernetes Tutorial Guide 📃
This tutorial provides a step-by-step guide on how to use Docker and Kubernetes to Dockerize a Gradle-based Spring application and an H2 database. By following this guide, you'll learn how to:

- Install Docker and set up a new Docker project.
- Initialize and configure Docker images for specific project requirements.
- Run the Dockerized Spring application and the H2 database within the Docker container.
- Ensure a consistent development environment across different systems.
- Use Kubernetes for orchestrating the Docker containers.

## Conclusion 🕵️‍♀️
Docker and Kubernetes were used for several reasons:

- Platform Compatibility: Docker is a platform that simplifies the process of managing application processes in containers. It's compatible with various operating systems, making it a convenient choice for developers.
- Performance: Docker containers are lightweight and run directly on the host machine's kernel. This can lead to better performance compared to virtual machines.
- Isolation: Docker provides strong isolation between containers. This is beneficial in a development environment as it ensures that processes running in one container do not interfere with those running in another.
- Integration with Docker Hub: Docker images can be published on Docker Hub, a cloud-based registry service. This provides a consistent workflow.
- Scalability and Availability: Kubernetes enhances the scalability and availability of the application, promoting a better separation of concerns and improved management of the application and the database.

In conclusion, by setting up a Dockerized Spring application and an H2 database, and orchestrating them using Kubernetes, you've created a consistent, reproducible, and isolated environment in which to run your project. This can help to reduce the "it works on my machine" problem, where code works on one developer's machine but not on another's due to differences in their setup. It can also make it easier to share your work with others, as they can simply start up the same Docker container to run your code.