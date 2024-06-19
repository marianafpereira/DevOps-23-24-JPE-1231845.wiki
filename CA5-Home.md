# Welcome to the wiki home for Class Assignment 5 (CA5)!

This section focuses on the practical application of continuous integration and continuous delivery (CI/CD) using Jenkins. The primary goal is to create Jenkins pipelines for two different projects: a "*gradle basic demo*" project and a "*springbootapp*" project.

In this section, we explore the application of Jenkins in automating several stages of the development process, including code checkout, assembly, testing, archiving of artifacts, and publishing Docker images to Docker Hub.

This approach ensures a consistent development environment across different systems, isolating all functionalities and dependencies from the host systems. The use of Jenkins, a leading open-source automation server that provides hundreds of plugins to support building, deploying, and automating any project, provides additional benefits such as improved performance, strong isolation between jobs, and compatibility with various systems.

The report documents the process of setting up Jenkins, configuring necessary development tools, and creating Jenkins pipelines. It also details the steps to set up and configure Jenkins pipelines, and how to run them.

By offering a comprehensive guide to setting up Jenkins pipelines, this section provides a comprehensive guide to automating and streamlining the development process, thereby improving productivity and efficiency.

## Introduction to Jenkins 📚
Jenkins is an open-source automation server that enables developers to build, test, and deploy their software. It allows developers to automate the parts of software development related to building, testing, and deploying, facilitating continuous integration and continuous delivery.

## Additional Resources 📚
For more detailed information and resources related to CA5, please refer to the following links:

- [Wiki Home](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA5-Home)
- [Glossary CA5](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Glossary-CA5)
- [Project Images For CA5](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Project-Images-For-CA5)
- [Readme](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/blob/master/CA5/README.md)

## Objectives of CA5 📍
CA5 aims to:
- Gain practical experience with Jenkins by creating Jenkins pipelines.
- Automate several stages of the development process, including code checkout, assembly, testing, archiving of artifacts, and publishing Docker images to Docker Hub.
- Document the process of setting up Jenkins, configuring necessary development tools, and running Jenkins pipelines.

## Jenkins Tutorial Guide 📃
This tutorial provides a step-by-step guide on how to use Jenkins to automate the development process. By following this guide, you'll learn how to:
- Install Jenkins and set up a new Jenkins project.
- Initialize and configure Jenkins pipelines for specific project requirements.
- Run the Jenkins pipelines and check the results.
- Ensure a consistent development environment across different systems.

## Conclusion 🕵️‍♀️
Jenkins was used for several reasons:

- **Platform Compatibility**: Jenkins is a platform that simplifies the process of managing application processes in pipelines. It's compatible with various operating systems, making it a convenient choice for developers.
- **Performance**: Jenkins pipelines are lightweight and run directly on the host machine. This can lead to better performance compared to other CI/CD tools.
- **Isolation**: Jenkins provides strong isolation between jobs. This is beneficial in a development environment as it ensures that processes running in one job do not interfere with those running in another.
- **Integration with GitHub**: Jenkins pipelines can be defined in a `*Jenkinsfile*` and stored in a Git repository, providing a consistent workflow.
- **Scalability and Availability**: Jenkins enhances the scalability and availability of the application, promoting a better separation of concerns and improved management of the application and the database.

In conclusion, by setting up Jenkins pipelines, you've created a consistent, reproducible, and isolated environment in which to run your project. This can help to reduce the "it works on my machine" problem, where code works on one developer's machine but not on another's due to differences in their setup. It can also make it easier to share your work with others, as they can simply start up the same Jenkins job to run your code.