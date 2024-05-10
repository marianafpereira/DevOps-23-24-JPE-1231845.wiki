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

This section provides a step-by-step guide to refine the setup and configuration of the virtual machine using VirtualBox (or UTM for Apple users with ARM64 architecture), and install additional necessary development tools.  

### Refining the Virtual Machine
1. Update VirtualBox or UTM:
Download the latest version of VirtualBox from Oracle's website or UTM from UTM's website if you are using an Apple machine with ARM64.
2. Updating the VM:
Open VirtualBox/UTM and select your VM.
Click on "Settings" and navigate to "System". Increase the Base Memory to at least 4096 MB for better performance.
Navigate to "Storage" and increase the size of the virtual hard disk if necessary.
3. Updating Ubuntu:
Start the VM and log in.
Open a terminal and run the following commands to update your system: sudo apt update && sudo apt upgrade
Networking Setup:
4.1 Update Host-Only Network:  
Open your VM application (e.g., VirtualBox).
Navigate to the Host Network Manager.
Select your host-only network and click on "Settings" to update the network configuration if necessary.
4.2 Update Networking for the VM:  
In your VM's settings, check Network Adapter 2 to ensure it's set to be a Host-only Adapter.
Check the IP range for the host-only network (e.g., 192.168.56.1/24).
Assign an appropriate IP from this range to the adapter, such as 192.168.56.5.
Additional Utilities
SSH Setup:
Check the status of the OpenSSH Server:systemctl status ssh
If necessary, update the SSH configuration and restart the SSH service:sudo systemctl restart ssh
FTP Setup:
Check the status of the vsftpd service:systemctl status vsftpd
If necessary, update the FTP configuration and restart the FTP service:sudo systemctl restart vsftpd
Software Installation
Once the Ubuntu server is up and running, proceed with installing the necessary software for your development environment:  
Update Your System:  
Open a terminal and run the following commands to update your system:sudo apt update sudo apt upgrade
1.1 Install Essential Tools:  
Git: To clone and manage your project repositories.sudo apt install git
Java Development Kit (JDK): Essential for running Java applications.sudo apt install openjdk-17-jdk openjdk-17-jre
Maven: For building and managing Java-based projects.sudo apt install maven
Gradle: For building and automating Java projects.
<pre> wget https://services.gradle.org/distributions/gradle-8.6-bin.zip sudo mkdir /opt/gradle sudo unzip -d /opt/gradle gradle-8.6-bin.zip echo "export GRADLE_HOME=/opt/gradle/gradle-8.6" >> ~/.bashrc echo "export PATH=$PATH:$GRADLE_HOME/bin" >> ~/.bashrc source ~/.bashrc </pre>
The version 8.6 was chosen for compatibility purposes with Gradle-built projects.
1.2 Verify Installations:  
Ensure all installations are correct by checking the versions of the installed software:git --version java -version mvn -version gradle -version
Following these steps will prepare your virtual machine with all the necessary tools and configurations to proceed with cloning your repository and running the projects. This setup ensures a standardized development environment that mimics a real-world server setup, providing a robust foundation for further development and learning.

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