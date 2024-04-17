# A

*Ant:* Ant is a Java-based build tool from Apache. Unlike Make, which uses shell commands, Ant uses XML to describe the build process and its dependencies.  Artifact: An artifact is a file or a set of files produced as a result of the build process. This could be a JAR, WAR, or EAR file, a zipped archive, a Docker image, etc.  

# B

*Backend:* Backend refers to the server-side components of a software application or website that are responsible for processing requests, managing data, and performing business logic. It interacts with the frontend to provide a complete application experience.

*Build.gradle:* This is the build configuration file for Gradle. It contains information about the project and configuration details used by Gradle to build the project. It includes the project dependencies, plugins, tasks, and many other settings.

# D

*Dependencies:* Dependencies are external libraries or modules that a project relies on to function correctly. Managing dependencies involves specifying and resolving the libraries required by a project during the build process.

# F

*Frontend:* Frontend refers to the part of a software application or website that users interact with directly. It typically includes the user interface elements, such as web pages, forms, and visual components.

# G

*Git Repository:* A Git repository is a storage location where a project's source code and version history are stored. It allows multiple developers to collaborate on a project, track changes, and manage different versions of the codebase.

*Git Tag:* A Git tag is a reference to a specific point in the version history of a Git repository. It is often used to mark significant milestones or releases in the development lifecycle of a project.

*Gradle:* Gradle is an advanced build automation tool that is designed to support the development lifecycle and help developers automate the building, testing, publishing, and deployment of software packages and other types of projects.


*Gradle.properties:* This optional file can be used to configure project-wide Gradle settings, such as the Java home directory, Gradle daemon parameters, and other build-related properties.  

*Gradle Wrapper:* These are the "Gradle Wrapper" scripts for Unix-based systems (gradlew) and Windows (gradlew.bat). They are used to run the project with a specific version of Gradle, even if it's not installed on the system. The version of Gradle to be used is specified in the gradle/wrapper/gradle-wrapper.properties file.  

*Gradle-wrapper.jar:* This is the Gradle Wrapper JAR file. It is a binary file that is used by the Gradle Wrapper scripts (gradlew and gradlew.bat) to execute the build.  

*Gradle-wrapper.properties:* This file is used by the Gradle Wrapper to define properties such as the Gradle version to be used for the build.

*Groovy:* Groovy is a dynamic programming language for the Java Virtual Machine (JVM) that is designed to enhance Java's syntax and provide features such as closures, dynamic typing, and concise syntax. It is commonly used for scripting and configuration in Gradle projects.

# H

*H2:* H2 is an open-source relational database management system written in Java. It is lightweight, fast, and embeddable, making it a popular choice for development and testing environments.

# I
*Ivy:* Ivy is a sub-project of Apache Ant and serves as a dependency manager. It is used in conjunction with Ant to handle project dependencies.  

*Ivysettings.xml:* The ivysettings.xml file is a configuration file used by Ivy to define how to resolve dependencies. It specifies the repositories to use for fetching dependencies, the conflict managers to use when dealing with conflicting dependencies, and other settings related to dependency resolution.

# J

*JPA:* JPA (Java Persistence API) is a Java specification for accessing, persisting, and managing data between Java objects and a relational database. It provides a high-level abstraction for database operations and is commonly used in Java-based applications for data persistence.

# K

*Kotlin:* Kotlin is a statically typed programming language for the JVM and Android that is designed to be concise, expressive, and interoperable with Java. It is an alternative to Groovy for writing Gradle build scripts.

# M
*Maven:* Maven is a build automation tool used primarily for Java projects. It addresses two aspects of building software: how software is built, and its dependencies.  

*Mvnw:* This is the "Maven Wrapper" script for Unix-based systems. It is used to run the project with a specific version of Maven, even if it's not installed on the system. The version of Maven to be used is specified in the .mvn/wrapper/maven-wrapper.properties file. 

*Mvnw.cmd:* This is the "Maven Wrapper" script for Windows. It is used to run the project with a specific version of Maven, even if it's not installed on the system. The version of Maven to be used is specified in the .mvn/wrapper/maven-wrapper.properties file.

# N

*npm:* npm is a package manager for JavaScript that is used to install, manage, and share JavaScript packages and dependencies. It is commonly used in frontend development to manage libraries and frameworks.

# P

*Pom.xml:* The pom.xml file is the fundamental unit of work in Maven. It is an XML file that contains information about the project and configuration details used by Maven to build the project. It includes the project dependencies, plugins, goals, build profiles, project version, and many other settings.

*Plugins:* Plugins are extensions to Gradle that provide additional functionality or integration with external tools and frameworks. They can be applied to a project to enable features such as compiling code, generating documentation, or managing dependencies.

*Project Structure:* The organization and arrangement of files, folders, and resources within a software project, defining how components relate to each other and how the project is built and deployed.

# R

*React:* React is a JavaScript library for building user interfaces, primarily for single-page applications. It's used for handling the view layer in web and mobile apps.  Rest Repositories: Rest Repositories is a Spring feature that allows exposing CRUD operations on a repository via REST. 

# S

*Settings.gradle:* This file is used by Gradle to configure the settings for the build. It includes settings such as the root project name and any included subprojects.

*Settings.xml:* This file is used by Maven for configuration of environment-specific settings. It includes settings such as the repository locations, proxy configurations, server credentials, and properties that can be used in POM files. This file is typically located in the .m2 directory in the user's home directory, but its location can be customized

*Spring Boot:* Spring Boot is an open-source Java-based framework for building stand-alone, production-grade Spring applications quickly and with minimal configuration. It simplifies the setup and development of Spring-based applications by providing defaults for common configurations and dependencies.

# T

*Tasks:* Tasks are atomic units of work in Gradle that represent actions to be executed, such as compiling code, running tests, or building artifacts. Tasks can depend on other tasks and can be customized or extended as needed.

*Thymeleaf:* Thymeleaf is a Java-based library used to create a web application view layer. It provides an optional approach to defining a text-based view directly from HTML files.  

# X

*XML:* XML (eXtensible Markup Language) is a markup language that defines a set of rules for encoding documents in a format that is both human-readable and machine-readable. It is often used in the configuration files of build tools like Ant and Maven.

# W

*Webpack:* Webpack is a module bundler for JavaScript applications. It takes modules with dependencies and generates static assets, such as JavaScript files, CSS files, and images, that are optimized for deployment in web browsers.

# .mvn

*.mvn:* This is a directory that can be located at the project's root directory. It contains the jvm.config and maven.config files which are used to configure JVM and Maven options respectively. The extensions.xml file can also be placed here to declare extensions that should be used by Maven.