Welcome to the wiki home for Class Assignment 3 (CA3) Part 2! This section focuses on the practical application of virtualization using Vagrant. The primary goal is to migrate and execute existing projects from previous assignments within a virtualized Ubuntu environment, ensuring a consistent development environment across different systems.

In this section it explores the application of virtualization using not only VirtualBox and Vagrant but also presents an alternative solution using Hyper-V. The objective remains the same: to migrate and execute existing projects from previous assignments within a virtualized Ubuntu environment.

This approach ensures a consistent development environment across different systems, isolating all functionalities and dependencies from the host systems. The use of Hyper-V, a virtualization technology developed by Microsoft, provides additional benefits such as improved performance, strong isolation between virtual machines, and compatibility with Windows systems.

The report documents the process of setting up the virtual machine (VM), configuring necessary development tools, and running two specific projects: a Spring Boot tutorial and a Gradle demonstration. It also details the steps to set up and configure the VMs using Hyper-V as the provider for Vagrant.

By offering an alternative solution using Hyper-V, this section provides a comprehensive guide to setting up a virtualized development environment, catering to different system requirements and preferences.

# Introduction to Vagrant :books:

[Vagrant](https://www.vagrantup.com/) is an open-source tool for building and managing virtualized development environments. It simplifies the process of creating and configuring virtual machines (VMs) for development, enabling developers to work in consistent environments across different systems. Vagrant achieves this by automating the setup of VMs using configuration files, known as Vagrantfiles, which define the VM's characteristics, such as the base image, networking, and provisioners.

# Additional Resources :books:

For more detailed information and resources related to CA3 Part 2, please refer to the following links:
- [Glossary](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Glossary-CA3-PART-2) A glossary of terms and concepts relevant to CA3 Part 2.;
- [Project Images](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Project-Images-For-CA3-Part2) Images and screenshots showcasing the setup and execution of projects within the virtualized environment.;
- [Project Repository]() Access to the project repository for further exploration and reference.

## Objectives of CA3 Part 2 :round_pushpin:

CA3 Part 2 aims to:
- Explore the application of virtualization using Vagrant.
- Migrate and execute existing projects within a virtualized Ubuntu environment.
- Document the process of setting up the virtual machine (VM), configuring necessary development tools, and running specific projects.

## Vagrant Tutorial Guide using Ubuntu :page_with_curl:
This tutorial provides a step-by-step guide on how to use Vagrant to migrate and execute existing projects within a virtualized Ubuntu environment. By following this guide, you'll learn how to:
- Install Vagrant and set up a new Vagrant project.
- Initialize and configure Vagrant boxes for specific project requirements.
- Clone existing projects into the VM and execute them within the virtualized environment.
- Ensure a consistent development environment across different systems.

## Hyper-V with Vagrant Tutorial Guide :page_with_curl:
This tutorial provides a step-by-step guide on how to use Vagrant with Hyper-V to migrate and execute existing projects within a virtualized Ubuntu environment. By following this guide, you'll learn how to:  
- Install Vagrant and enable Hyper-V on your system.
- Set up a new Vagrant project compatible with Hyper-V.
- Initialize and configure Vagrant boxes for specific project requirements.
- Clone existing projects into the VM and execute them within the virtualized environment.
- Ensure a consistent development environment across different systems using Hyper-V.

This alternative solution is particularly useful for developers using Windows 10 Pro, Enterprise, and Education editions, as Hyper-V is a virtualization technology developed by Microsoft and is natively available on these systems.

# Conclusion :female_detective:

Hyper-V was used as an alternative solution for several reasons:

1. **Platform Compatibility**: Hyper-V is a virtualization technology developed by Microsoft and is natively available on Windows 10 Pro, Enterprise, and Education editions. This makes it a convenient choice for developers using these operating systems.

2. **Performance**: Hyper-V is a Type 1 hypervisor, which means it runs directly on the host's hardware. This can lead to better performance compared to Type 2 hypervisors, which run as software on an operating system.

3. **Isolation**: Hyper-V provides strong isolation between virtual machines. This is beneficial in a development environment as it ensures that processes running in one VM do not interfere with those running in another.

4. **Integration with Vagrant**: Vagrant supports Hyper-V as a provider. This means you can manage Hyper-V VMs using the same Vagrant commands as for other providers, providing a consistent workflow.

5. **Support for Advanced Features**: Hyper-V supports advanced virtualization features such as dynamic memory management and virtual hard disk formats. These features can help optimize the use of system resources.

Hyper-V was chosen as an alternative solution due to its compatibility with Windows, performance benefits, strong isolation, integration with Vagrant, and support for advanced features. This further enhances the benefits of using a virtualized development environment, as it allows for more efficient use of system resources, improved performance, and greater flexibility in managing and configuring your development environment.

So, as a conclution, setting up a virtualized development environment using Vagrant and Ubuntu/Hyper-V means that you have created a software-based representation of a physical computer system. This virtual machine (VM) can run an operating system and applications just like a physical computer.  

Vagrant is a tool for building and managing virtual machine environments. It provides a simple command-line client for managing these environments, and an interpreter for the text-based definitions of what each environment looks like, in the form of Vagrantfiles.  

The Vagrantfile you've used sets up two VMs: a database VM and a web server VM. Both VMs are running Ubuntu 20.04 and are isolated from each other and the host machine. This isolation ensures that the development environment is consistent across different systems, as it's not affected by the specific configuration of the host machine.  

The database VM runs an H2 server, a lightweight database that can be embedded in Java applications. The web server VM runs a Spring Boot application, a Java-based framework used to create stand-alone, production-grade Spring based applications.  

The provisioning scripts in the Vagrantfile install necessary packages, clone a Git repository, build a project with Gradle, and run the project. This means that once the VMs are up and running, your project is ready to go.  

In conclusion, by setting up a virtualized development environment using Vagrant and Ubuntu/Hyper-V, you've created a consistent, reproducible, and isolated environment in which to run your project. This can help to reduce the "it works on my machine" problem, where code works on one developer's machine but not on another's due to differences in their setup. It can also make it easier to share your work with others, as they can simply start up the same VM to run your code.