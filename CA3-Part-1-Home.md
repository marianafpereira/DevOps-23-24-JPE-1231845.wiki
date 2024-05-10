# Introduction :books:

Welcome to the wiki home for Class Assignment 3 (CA3) Part 1! This section explores the practical application of virtualization techniques using tools like VirtualBox and Vagrant. The primary objective is to migrate and execute existing projects from prior assignments within a virtualized Ubuntu environment. By doing so, we aim to achieve a consistent development environment across various systems, isolating all functionalities and dependencies from the host systems.

# Table of Contents :books:
- *[Project Setup](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#project-setup-pushpin)*
- *[CA3 Part 1 - Virtualization with VirtualBox](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#ca3-part-1---virtualization-with-virtualbox-%EF%B8%8F)*
- *[Troubleshooting and Issues](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#troubleshooting-and-issues-%EF%B8%8F)*
- *[Conclusion](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#conclusion-)*
- *[Version Control and Documentation](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#version-control-and-documentation-)*

## Introduction and Objectives of Part 1

CA3 Part 1 focuses on:
- Understanding and implementing virtualization using VirtualBox and Vagrant.
- Migrating and executing existing projects within a virtualized Ubuntu environment.
- Documenting the setup process and configurations.
- Running specific projects: a Spring Boot tutorial and a Gradle demonstration.

## Project Setup :pushpin:

This section provides comprehensive guidelines for setting up and configuring the virtual machine (VM) using VirtualBox or UTM for Apple users with ARM64 architecture. Additionally, it covers the installation of necessary development tools.

### Creating the Virtual Machine
1. *Download and Install VirtualBox or UTM:* Obtain VirtualBox from Oracle's website or UTM from the respective website for Apple users with ARM64 architecture.
2. *Setting Up a New VM:* Create a new virtual machine, name it, choose the appropriate settings, allocate memory, and create a virtual hard disk.
3. *Installing Ubuntu:* Download the Ubuntu Desktop ISO, mount it to your VM, and follow the on-screen instructions to install Ubuntu.
4. *Virtualization and Networking Setup:* Configure host-only networking and set up networking for the VM.
5. *Initial VM Setup:* Start the VM, log in, update repositories, install necessary network tools, and configure the network interface.

### Software Installation 🛠️

Once the Ubuntu server is up and running, proceed with installing essential software for your development environment, including Git, Java Development Kit (JDK), Maven, and Gradle.

## Project Migration and Setup 🛠️

This section outlines the steps to clone project repositories into the virtual machine and set up the environment for running the projects. Specifically, it covers the migration and setup process for the "Spring Boot tutorial basic project" and the "gradle_basic_demo" project from previous assignments.

### Cloning the Repository 🛠️

1. *Open a Terminal in Your VM:* Access the terminal through your VM's interface or SSH.
2. *Clone Your Repository:* Navigate to a directory, clone your repository, and enter the directory containing the projects.

### Setting Up the Projects 🛠️

Configure Maven Wrapper and Gradle Wrapper, then proceed with building and running the projects.

## Troubleshooting and Issues 🛠️

This section addresses common problems that may arise during the setup and use of the virtualized environment, along with recommended solutions to ensure smooth operation of development projects.

# Conclusion 📚

Upon completion of CA3 Part 1, we will have successfully set up a virtualized development environment using VirtualBox and migrated two key projects into this environment. This exercise not only enhances our understanding of virtualization technology but also equips us with valuable skills in configuring and managing isolated development environments. These skills are crucial in a professional setting where development and testing environments often need to mirror production environments closely.  

## Version Control and Documentation 📚

Maintaining a detailed history of changes and proper documentation is essential for project management and future reference. This section provides guidelines on how to manage our version control commitments and documentation effectively.  
- *[Committing Changes to Your Repository](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/commits/master/):* Make regular commits with descriptive messages to keep track of changes effectively.
- *[Tagging for Release](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/tags):* Tag your repository to mark the version corresponding to your submission.
- *[Documentation](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki):* Document all steps, configurations, and decisions in the readme file using Markdown syntax for clarity and professionalism.

By following these practices, we ensure that our project is not only well-documented for grading purposes but also prepared for any further development or deployment phases that might follow in your educational or professional journey.