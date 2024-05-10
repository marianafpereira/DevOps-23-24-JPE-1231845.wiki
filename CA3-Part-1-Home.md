# Introduction :books:

In this segment, we delve into the practical application of virtualization using VirtualBox. The goal is to migrate and execute existing projects from previous assignments within a virtualized Ubuntu environment. This approach ensures a consistent development environment across different systems, isolating all functionalities and dependencies from the host systems.  

Throughout this tutorial, we will embark on a hands-on journey, from setting up the virtual machine to running two specific projects: a Spring Boot tutorial and a Gradle demonstration. By following the step-by-step instructions provided in this guide, you will gain a comprehensive understanding of these tools' capabilities and their role in modern software development workflows.  

So, let's roll up our sleeves, dive into the world of VirtualBox, and unlock the potential of efficient software development practices.

# Table of Contents :books:
- *[Project Setup](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#project-setup-pushpin)*
- *[CA3 Part 1 - Virtualization with VirtualBox](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#ca3-part-1---virtualization-with-virtualbox-%EF%B8%8F)*
- *[Troubleshooting and Issues](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#troubleshooting-and-issues-%EF%B8%8F)*
- *[Conclusion](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#conclusion-)*
- *[Version Control and Documentation](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/CA3-Part-2-Home#version-control-and-documentation-)*

## Project Setup :pushpin:

The initial setup part of the text serves as a foundational step for anyone intending to work on or contribute to this project. Its existence is crucial for several reasons:  
- *Standardization:* By providing clear instructions for setting up the project environment, the initial setup ensures that all team members or users start from the same baseline. This helps maintain consistency across different development environments and reduces the likelihood of configuration errors.
- *Ease of Onboarding:* New contributors or team members joining the project can quickly get up to speed by following the provided setup instructions. This reduces the time required for onboarding and allows new members to start contributing effectively sooner.
- *Version Control:* The initial setup includes steps for cloning the project repository, initializing a Git repository, and setting up Git tags. This ensures proper version control practices are followed from the outset, enabling easy tracking of changes and collaboration among team members.
- *Environment Preparation:* The setup process involves removing the existing Git history, copying the application files to a new directory, and initializing a new Git repository. These steps prepare the development environment for further customization and development activities without carrying over unnecessary baggage from previous iterations.
- *Documentation:* The setup instructions also serve as documentation for future reference. They provide a record of the steps taken to initialize the project and can be helpful for troubleshooting, reproducing the setup in other environments, or revisiting the setup process after some time has passed.

Overall, the main goal of the initial setup is to establish a clean, standardized, and well-documented starting point for this project, laying the groundwork for subsequent development tasks and ensuring a smooth and consistent development experience for all involved.

# CA3 Part 1 - Virtualization with VirtualBox 🛠️

In this section, we outline a series of tasks aimed at leveraging VirtualBox as a virtualization tool to enhance the existing project structure and functionality. The main goal of this section is to introduce and apply practical aspects of VirtualBox usage in software development, specifically focusing on:  
- *Project Enhancement:* Transforming the basic version of the Tutorial application using VirtualBox to improve its structure, manage dependencies more effectively, and automate build processes.
- *Skill Development:* Providing hands-on experience with VirtualBox tools to develop essential skills for contemporary software development practices.

In the *"CA3 Part 1 - Virtualization with VirtualBox"* section, the following steps are undertaken:  
- *Virtual Machine Setup:* A new virtual machine is set up using VirtualBox, including necessary configurations like network settings, memory allocation, and storage setup.
- *Ubuntu Installation:* Ubuntu is installed on the virtual machine, and necessary packages and tools are installed for the development environment.
- *Project Setup:* The project files are copied into the virtual machine, replacing the existing structure with a basic Spring application built using VirtualBox.
- *Task Execution and Testing:* VirtualBox tasks are executed to verify the available tasks and test the application using *vagrant up* and *vagrant ssh*.
- *Frontend Integration:* Frontend code from the basic tutorial is integrated into the project, including *JavaScript* files, *webpack* configuration, and *package.json*. Dependencies are managed using *npm*.
- *Plugin Integration:* The necessary VirtualBox plugins are added to handle frontend code compilation and execution.
- *Configuration:* The *Vagrantfile* is updated to configure the frontend plugin with specific settings related to node version and script execution.
- *Build Process:* The *vagrant up* command is executed to run tasks associated with frontend code, generating necessary files.
- *Task Customization:* VirtualBox tasks are customized to copy generated jar files to a *"dist"* folder and eliminate webpack-generated files before the clean task.
- *Cleanup and Integration:* The project is cleaned using *vagrant destroy*, and if everything works as expected, the changes are merged back to the main branch.

Overall, this section aims to demonstrate the practical application of VirtualBox in enhancing project structure, managing dependencies, and automating build processes, thereby equipping developers with valuable skills for efficient software development.

# Troubleshooting and Issues 🛠️

In this section, we outline common problems that may arise during the setup and use of the virtualized environment, along with recommended solutions to ensure smooth operation of our development projects.  
- *[Network Configuration Errors]()*
- *[Software Dependency Issues]()*
- *[Performance Issues]()*
- *[Access Permissions]()*

# Conclusion 📚

Upon completion of CA3 Part 1, we will have successfully set up a virtualized development environment using VirtualBox and migrated two key projects into this environment. This exercise not only enhances our understanding of virtualization technology but also equips us with valuable skills in configuring and managing isolated development environments. These skills are crucial in a professional setting where development and testing environments often need to mirror production environments closely.  

# Version Control and Documentation 📚

Maintaining a detailed history of changes and proper documentation is essential for project management and future reference. This section provides guidelines on how to manage our version control commitments and documentation effectively.  
- *[Committing Changes to Your Repository](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/commits/master/)*
- *[Tagging for Release](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/tags)*
- *[Documentation](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki)*

By following these practices, we ensure that our project is not only well-documented for grading purposes but also prepared for any further development or deployment phases that might follow in your educational or professional journey.