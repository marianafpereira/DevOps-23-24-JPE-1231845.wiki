# Welcome to the DevOps-23-24-JPE-1231845 wiki! :wave:

## Version Control with Git :clipboard:

### Assignment Overview: :round_pushpin:

* Start Date: February 26
* End Date: March 13
* Development Repository: Individual repository created for DevOps purposes

### CA1: Operative Guidelines :straight_ruler:

Use of private repository created in the previous week.
Utilize Git through the command line interface.
Employ Tutorial React.js and Spring Data REST application from the "basic" folder within the repository.
Creation of Bitbucket issues for primary tasks.
Organize files specific to each assignment within dedicated folders.
Provide a technical report in the readme.md file related to the assignment.
Multiple commits are anticipated throughout the assignment.

### CA1: Goals/Requirements (1/3) :straight_ruler:

Assignment divided into two parts: first week without branches and second week utilizing branches.
In the first part, work solely on the master branch.
Copy Tutorial React.js and Spring Data REST Application code into a new folder named CA1.
Commit changes and use tagging to mark application versions (major.minor.revision).
Develop a new feature, adding a field to record employee years within the company.
Include support for the new field, add unit tests, and debug server and client components.
Upon completion, commit changes, create a new tag, and mark repository with tag ca1-part1.

### CA1: Goals/Requirements (2/3) - First Week, no branches :straight_ruler:

Develop solely on the master branch.
Copy application code into a new folder.
Commit changes and apply version tagging.
Introduce a new feature: adding a field for employee tenure.
Include support, unit tests, and debug as necessary.
Upon completion, commit changes, create a new tag, and mark repository accordingly.

### CA1: Goals/Requirements (3/3) - Second Week, using branches :straight_ruler:

Utilize the master branch for publishing stable application versions.
Develop new features in separate branches named after the feature.
Create branches for fixing bugs.
Debug server and client components.
Merge completed features and bug fixes into master, creating new tags accordingly.
Mark repository with tags indicating completion of each part of the assignment.

### CA1: Alternative Solution :pushpin:

Present an alternative technological solution for version control not based on Git.
Analyze how the alternative tool compares to Git regarding version control features.
Describe how the alternative tool could be used to achieve the goals presented in the assignment.
Implement the alternative design presented in the assignment.

### Technical Report Requirements: :page_with_curl:

Produce a technical report in the readme.md file located in the repository folder related to CA1.
Use markdown syntax.
Include sections describing analysis, design, and implementation of requirements.
Follow a tutorial-style format.
Include steps used to achieve requirements and justifications for options.
Include sections dedicated to the analysis and implementation of the alternative solution.

## Introduction :round_pushpin:

Welcome to the repository for the first class assignment of the DevOps course. This project is a demonstration of various DevOps practices and tools, including Git for version control, Spring Boot for backend development, and React for frontend development.
This is a technical report for de Class Assignment 1, of the DevOps class from the "Switch - Curso de Especialização em Desenvolvimento de Software" made by Mariana Pereira, student nº 1231845.
In this assignment, I have extended an existing Employee Management System from a GitHub repository. The original system allows for the creation of Employee records with various attributes such as name and job title. I have added additional fields, including years of experience and email. I have also incorporated unit testing to ensure the validity of the data and the correct functionality of the new fields.
This README file serves as a guide to the structure of the project, the steps taken during development, and the commands used. It is divided into several sections, each detailing a specific part of the assignment.

The project involves extending the functionality of an Employee Management System by adding new fields to the Employee entity and creating unit tests for these fields. The process involves creating issues on GitHub, creating new branches for each feature, adding the new fields to the Employee entity, creating unit tests, merging the changes into the master branch, committing the changes, pushing the commits to a remote repository, and creating and pushing tags. 
The new fields added include jobYears, jobTitle, and email. The email field also includes validation. The project demonstrates the use of Git for version control.

Please refer to the individual sections for a detailed explanation of each step. We hope this document helps you understand the processes and practices used in this assignment.

## Part 1: Direct Work on Master Branch :file_folder:

### Objective :heavy_check_mark:

To implement the initial setup and a new feature directly on the master branch without using additional branches.

## 1. Tutorial for v1.0.0 :wrench:

The first step in the assignment is to create a new Git repository and set it up for the project. This involves creating a new repository on GitHub, initializing a local repository and pushing the initial commit to the remote repository.

In this part of the project, we are setting up a new Git repository for the Employee Management System. Here's a detailed explanation of each step:  
1. The first step is to create a new repository on GitHub. This is done by navigating to GitHub, clicking on the "New" button, and following the prompts to create a new repository.  
2. Once the repository is created on GitHub, a new folder is created locally for the repository. This can be done using the file explorer on your computer or through the command line with the mkdir command.  
3. After creating the local folder, navigate into this folder using the command line and initialize a new Git repository with the git init command. This command creates a new Git repository in the current directory.  
4. To ensure that certain files and directories are not tracked by Git, a .gitignore file is created. This file specifies intentionally untracked files that Git should ignore. Files already tracked by Git are not affected. In this case, the .idea directory is added to the .gitignore file to ensure that it is ignored during version control.  
5. The next step is to link the local Git repository to the remote repository on GitHub. This is done using the git remote add origin <repository-url> command, where <repository-url> is the URL of the repository on GitHub. After linking the local and remote repositories, the status of the Git repository can be checked using the git status command. This command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven’t, and which files aren’t being tracked by Git.  
6. All the files in the local repository are then added to the Git staging area using the git add . command. This command adds all the files in the current directory to the staging area, preparing them for the next commit.  
7. The changes are then committed to the local Git repository using the git commit -m "[Initial] commit" command. This command creates a new commit with a message indicating what changes were made.  
8. Finally, the changes are pushed to the main branch of the remote repository on GitHub using the git push -u origin main command. This command pushes the commits on the main branch to the remote repository named origin.  

These steps demonstrate the initial setup of a Git repository, including creating a new repository on GitHub, initializing a local Git repository, linking the local and remote repositories, adding files to the Git staging area, committing changes, and pushing commits to a remote repository.

## Procedures For The CA1 :clipboard:

### Overview :chart_with_downwards_trend:

The assignment comprises several essential tasks:

1. Copying Code: Transfer the Tutorial React.js and Spring Data REST Application code into a new folder named CA1.
2. Copy Necessary Files: Duplicate the Basic directory and the "pom.xml" file into the new CA1 folder.
3. Commit and Push: Commit the changes and push them to the repository.
4. Tag Initial Version: Tag the initial version as v1.1.0 and push the tag to the server.
5. Develop New Feature: Add a "jobYears" field to the Employee entity as a new feature.
6. Create Unit Tests: Develop unit tests for the new field and ensure validation for integer values only.
7. Debugging: Identify and rectify any issues in the server and client components of the solution.
8. Commit and Tag: Commit the new feature, push the changes, and tag the repository as v1.2.0.
9. End Part-One: Conclude the first part by tagging the repository with ca1-part1.
10. Branch Development: Create branches named after the features for developing new functionalities. For example,
    establish a branch named "email-field" to incorporate a new email field into the application.
11. Tag Repository: Tag the repository as v1.3.0.
12. Bug Fixing Branch: Create a branch called fix-invalid-email to address issues with invalid email entries. Ensure
    that the server only accepts Employees with valid email addresses.
13. Merge and Tag: Merge the bug fix branch into the master branch and tag the repository as v1.3.1.
14. Assignment Conclusion: Mark the repository with the tag ca1-part2 upon completing the assignment.

## 2. Tutorial for ca-part1 :wrench:

To complete the tasks outlined in the assignment, follow these steps using the command line or Git Bash:

#### 1. Copying the Tutorial Application :black_nib:

The initial steps of the assignment involve setting up the project repository. This is done by cloning an existing
repository from GitHub into a new folder named CA1. Here's a detailed explanation of each step:

1. Copy the Repository Link: The first step is to copy the link of the repository you want to clone. In this case, the
   repository is the Spring Guides tutorial for a React.js and Spring Data REST application. The link to this repository
   is https://github.com/spring-guides/tut-react-and-spring-data-rest.
2. Clone the Repository: Once you have the link, navigate to the CA1 folder in your terminal. Here, you will clone the
   repository using the git clone command followed by the repository link. This command creates a copy of the repository
   on your local machine. The command should look like this: git
   clone https://github.com/spring-guides/tut-react-and-spring-data-rest.  
   After running this command, you should have a copy of the tutorial application in your CA1 folder. You can verify
   this by checking the contents of the CA1 folder. These steps set up the initial project structure and prepare it for
   further development. In the following steps of the assignment, you will modify this application to add new features
   and functionality.

#### 2. Running the Spring Boot Application :computer:

The initial steps of the assignment involve setting up the project repository. This is done by adding all the files in
the current directory to the Git staging area, moving the files from the tut-react-and-spring-data-rest folder to the
CA1 folder, removing the .git folder that is inside the CA1 folder, creating issues on GitHub for each task or feature
that needs to be implemented, moving to the CA1 folder, running the Spring Boot application, and accessing the
application by navigating to http://localhost:8080 in a web browser. Here's a detailed explanation of each step:

1. Add all files to the repository: Use the git add . command to add all files in the current directory to the Git
   staging area. This prepares the files for the next commit.
2. Move files: Remove the files from the tut-react-and-spring-data-rest folder and put them inside of the CA1 folder.
   This helps to organize the project structure.
3. Remove the .git folder: Remove the .git folder that is inside the CA1 folder. This is necessary to avoid nested Git
   repositories which can cause confusion and unexpected behavior.
4. Create issues on GitHub: For each task or feature that needs to be implemented, create an issue on GitHub. When you
   commit your changes, you can associate them with the corresponding issue.
5. Move to the CA1 folder: Use the cd CA1 command to navigate to the CA1 folder in your terminal.
6. Run the Spring Boot application: Use the .\mnnw spring-boot:run command to compile and run the Spring Boot
   application.
7. Access the application: Once the application is running, you can access it by navigating to http://localhost:8080 in
   your web browser. You should see the initial page of the application.

These steps set up the project repository and prepare it for further development. As you continue to work on the
project, you will create more issues, make more commits, and create more tags to track your progress.

#### 3. Tutorial for V1.1.0 :wrench:

The initial steps of the assignment involve setting up the project repository. This is done by copying the 'basic'
directory and the 'pom.xml' file from the 'tut-react-and-spring-data-rest' directory to the 'CA1' directory,
initializing a new Git repository in the 'CA1' directory, adding all the files in the 'CA1' directory to the Git staging
area, committing the changes with a message that includes the issue number, and pushing the changes to the main branch
of the remote repository. Here's an explanation of the steps:

1. Copy the 'basic' directory and 'pom.xml' file: The first step is to copy the 'basic' directory and the 'pom.xml' file
   from the 'tut-react-and-spring-data-rest' directory to the 'CA1' directory. This can be done using the cp -r
   tut-react-and-spring-data-rest/basic CA1 and cp tut-react-and-spring-data-rest/pom.xml CA1 commands.
2. Navigate to the 'CA1' directory: Once the necessary files have been copied, navigate to the 'CA1' directory using the
   cd CA1 command.
3. Initialize a new Git repository: In the 'CA1' directory, initialize a new Git repository using the git init command.
4. Add all files to the Git staging area: After initializing the Git repository, add all the files in the 'CA1'
   directory to the Git staging area using the git add . command.
5. Commit the changes: The changes are then committed using the git commit -m "#x message" command. This command creates
   a new commit with a message that includes the issue number. The "#x" in the commit message is a placeholder for the
   issue number associated with the commit.
6. Push the changes: Finally, the changes are pushed to the main branch of the remote repository using the git push
   origin main command.

These steps set up the project repository and prepare it for further development. As you continue to work on the
project, you will create more issues, make more commits, and create more tags to track your progress.

#### 4. Tutorial for V1.2.0, V1.2.1 and ca1-part1 :wrench:

In this part of the project, we are extending the functionality of the Employee Management System by adding a new field
to the Employee entity and creating unit tests to ensure the correct functionality of this new field. Here's a detailed
explanation of each step:

1. Open the project in your preferred IDE, ensuring that Maven is loaded and all permissions are granted to the project.
   This is necessary for the successful compilation and execution of the project.
2. Add the new field to the Employee entity as specified in the GitHub issue. In this case, the email field is added.
   This field represents the email of an employee. This is done by modifying the Employee.java file in the
   src/main/java/com/greglturnquist/payroll directory.
3. Create unit tests for the new email field. This is done by adding new test methods to the EmployeeTest.java file in
   the src/test/java/com/greglturnquist/payroll directory. These tests ensure that the email field is functioning as
   expected.
4. Commit the changes to the local Git repository using the git commit -m "[Feature] #IssueNumber Added email field and
   unit tests" command. This command creates a new commit with a message indicating what changes were made. The
   #IssueNumber in the commit message links the commit to the corresponding GitHub issue.
5. Push the changes to the remote Git repository using the git push origin master command. This command pushes the
   commits to the master branch of the remote repository.
6. Create a new tag named v1.3.0 using the git tag v1.3.0 command. This command creates a new tag that marks the point
   in the repository's history where the email field was added.

These steps extend the functionality of the Employee Management System by adding a new field to the Employee entity and
creating unit tests for this new field. They also demonstrate the use of Git for version control, including committing
changes, pushing commits to a remote repository, and creating and pushing tags.

## Part 2:  Work with Branches :deciduous_tree:

### Objective :heavy_check_mark:

To implement new features and fixes on separate branches, then merge these branches into the master branch. 
This approach allows for isolated development of each feature or fix, reducing the risk of conflicts and making it easier to track changes.

#### 1. Tutorial for V1.3.0 :wrench:

In this part of the project, we are extending the functionality of the Employee Management System by adding a new field,
email, to the Employee entity and ensuring that the server only accepts Employees with valid email addresses. Here's a
detailed explanation of each step:

1. Create a new branch for the bug fix. This can be done either through the command line using the git checkout -b
   fix-invalid-email command or through the IDE. Creating a new branch for each feature or task helps keep the work
   organized and isolated from other tasks.
2. Once the new branch is created, modify the Employee entity to include validation for the email field. This involves
   modifying the Employee.java file in the src/main/java/com/greglturnquist/payroll directory and adding the necessary
   code for the new field.
3. After adding the email validation, create unit tests to ensure the correct functionality of this new field. These
   tests are added to the EmployeeTest.java file in the src/test/java/com/greglturnquist/payroll directory.
4. With the new field added and the unit tests created, the next step is to merge the changes from the fix-invalid-email
   branch into the master branch. This can be done either through the IDE or using the command line with the git
   checkout master and git merge fix-invalid-email commands.
5. After merging the changes, they are committed to the local Git repository using the git commit -m "[Fix] #IssueNumber
   Fixed invalid email entries" command. This command creates a new commit with a message indicating what changes were
   made. The #IssueNumber in the commit message links the commit to the corresponding GitHub issue.
6. The changes are then pushed to the remote Git repository using the git push origin master command. This command
   pushes the commits to the master branch of the remote repository.
7. A new tag named v1.3.1 is created using the git tag v1.3.1 command. This command creates a new tag that marks the
   point in the repository's history where the email validation was added.
8. The v1.3.1 tag is then pushed to the remote Git repository using the git push origin v1.3.1 command. This command
   pushes the v1.3.1 tag to the remote repository.
9. Finally, the GitHub issue created for the email validation is closed. This indicates that the task associated with
   the issue has been completed.

These steps extend the functionality of the Employee Management System by adding email validation to the Employee entity
and creating unit tests for this new field. They also demonstrate the use of Git for version control, including creating
branches, merging changes, committing changes, pushing commits to a remote repository, and creating and pushing tags.

#### 2. Tutorial for V1.3.1 and ca1-part2 :wrench:

In this part of the project, we are enhancing the functionality of the Employee Management System by adding validation
to the email field in the Employee entity. Here's a detailed explanation of each step:

1. Create two issues on GitHub for adding the validation to the email field and for the fix-invalid-email branch. These
   issues will help track the progress of this feature and link the changes to this specific task.
2. Create a new branch to work on this feature. This can be done either through the command line using the git checkout
   -b fix-invalid-email command or through the IDE. Creating a new branch for each feature or task helps keep the work
   organized and isolated from other tasks.
3. Once the new branch is created, add the validation for the email field to the Employee entity. This involves
   modifying the Employee.java file in the src/main/java/com/greglturnquist/payroll directory and adding the necessary
   code for the new validation.
4. After adding the validation for the email field, create unit tests to ensure the correct functionality of this new
   validation. These tests are added to the EmployeeTest.java file in the src/test/java/com/greglturnquist/payroll
   directory.
5. With the new validation added and the unit tests created, the next step is to merge the changes from the
   fix-invalid-email branch into the master branch. This can be done either through the IDE or using the command line
   with the git checkout master and git merge fix-invalid-email commands.
6. After merging the changes, commit them to the local Git repository using the git commit -m "[Feature] #IssueNumber
   Added email field and unit tests" command. This command creates a new commit with a message indicating what changes
   were made. The #IssueNumber in the commit message links the commit to the corresponding GitHub issue.
7. Push the changes to the remote Git repository using the git push origin master command. This command pushes the
   commits to the master branch of the remote repository.
8. Create a new tag named v1.3.1 using the git tag v1.3.1 command. This command creates a new tag that marks the point
   in the repository's history where the validation for the email field was added.
9. Push the v1.3.1 tag to the remote Git repository using the git push origin v1.3.1 command. This command pushes the
   v1.3.1 tag to the remote repository.
10. Create a new tag named ca1-part2 using the git tag ca1-part2 command. This command creates a new tag that marks the
    end of the second part of the assignment.
11. Push the ca1-part2 tag to the remote Git repository using the git push origin ca1-part2 command. This command pushes
    the ca1-part2 tag to the remote repository.
12. Finally, close the GitHub issues created for the email field validation and the fix-invalid-email branch. This
    indicates that the tasks associated with these issues have been completed.

These steps extend the functionality of the Employee Management System by adding validation to the email field in the
Employee entity and creating unit tests for this new validation. They also demonstrate the use of Git for version
control, including creating branches, merging changes, committing changes, pushing commits to a remote repository, and
creating and pushing tags.

## Part 3 - Examination of an Alternative Version Control Solution: Mercurial SCM :thought_balloon:

Mercurial, like Git, is a free, distributed version control system, also known as a revision control system or Mercurial
source control. It's utilized by software development teams to manage and track changes across projects. Despite its
popularity declining since its release in 2005, it's still employed by major organizations such as Facebook and Mozilla.

Mercurial's main difference from Git lies in its branching structure. While Git allows for the creation, deletion, and
switching of branches at any time, making the branches lightweight, Mercurial has a more complex, permanent branching
structure. This can lead to a cluttered repository and requires extra care to avoid committing changes to the wrong
branch.

Another difference is how they handle the staging area. In Git, the staging area is separate from the working directory,
where changes are stored before they are committed to the repository. In Mercurial, the staging area is not separate
from the working directory, which can make managing changes more difficult and prone to errors.

Mercurial can be more user-friendly due to its simplicity, especially for beginners. However, Git's power and
flexibility make it the preferred choice for most developers.

To set up a repository in Mercurial, you would follow similar steps to Git, but with Mercurial's specific commands. For
example, to create a new branch in Mercurial, you would use hg branch <branchname>.
To switch to the new branch, you would use hg update <branchname>. To merge the new branch into the main branch, you
would use hg merge <branchname>.

Mercurial also has a set of useful commands similar to Git, such as hg clone to create a copy of an existing repository,
hg pull to pull changes from a remote repository, hg update to update the working directory to a specific revision, and
hg log to view the history of the repository.

In conclusion, both Git and Mercurial are powerful version control systems with their own strengths and weaknesses. The
choice between the two depends on the specific requirements of the project, the team's familiarity with the tools, and
the existing infrastructure and tooling.

The subsequent section offers an examination of Mercurial as an alternative version control solution to Git. It
emphasizes its features, contrasts with Git, and its potential application to the assignment objectives. However, it was
not utilized in the assignment.

### 1. Contrast with Git :clipboard:

1. Simplicity: Mercurial is frequently commended for its simplicity and direct command set. Novice users might perceive
   Mercurial to be more accessible than Git, which possesses a steeper learning curve due to its more comprehensive set
   of features and commands.
2. Branching and Merging: Both Git and Mercurial support branching and merging, but Git's model permits more
   flexibility. Git branches are lightweight and can be effortlessly created, merged, and deleted, which encourages
   experimenting with new features. Mercurial employs a slightly different approach, where branches are permanent and
   clones are frequently used for feature development.
3. Performance: Git generally offers superior performance for large projects due to its efficient management of branches
   and its compressed data format. However, Mercurial provides adequate performance for most projects and can be simpler
   to use for basic operations.
4. Tooling and Integration: Git has a broader adoption, which means more tools and integrations are available, including
   popular platforms like GitHub, GitLab, and Bitbucket. Mercurial is supported by many tools as well, but the ecosystem
   is smaller.
5. Closing Issues: Issues can be closed in the same manner as Git, using the respective platform's interface or by
   including the issue number in the commit message.
6. The Mercurial commands are similar to Git, but the workflow and concepts differ slightly. Mercurial's simplicity and
   direct command set may be advantageous for some projects, particularly for teams with less experience in version
   control. However, Git's broader adoption and ecosystem make it the preferred choice for many projects, particularly
   those that require extensive tooling and integration.
7. The choice between Git and Mercurial depends on the specific requirements of the project, the team's familiarity with
   the tools, and the existing infrastructure and tooling. Both systems are capable of achieving the objectives outlined
   in this assignment, but the workflow and commands will differ.
8. Installation and Setup: Provide a brief guide on how to install and set up Mercurial on different operating systems.
   This can be helpful for beginners who are not familiar with the process.
9. Detailed Command Explanation: While you have provided some Mercurial commands, you could go into more detail about
   what each command does and when to use it. This can help users understand the workflow better.
10. Case Studies or Examples: Provide real-world examples or case studies of projects that use Mercurial. This can give
    readers a better understanding of how Mercurial is used in practice.
11. Comparison Table: A side-by-side comparison table of Git and Mercurial features can be a quick and easy reference
    for readers.
12. Troubleshooting Guide: Common errors or issues that users might encounter when using Mercurial and how to resolve
    them.
13. Community and Support: Information about the Mercurial community, how to get support, and where to find additional
    resources for learning Mercurial.

## Conclution :female_detective:

In the course of this project, I encountered a few challenges and learned several important concepts. One of the major difficulties I faced was related to the merging of branches. In the process of merging branches, I initially did not use the git merge --no-ff command. This command prevents a fast-forward merge, which occurs when the current branch hasn't diverged from the target branch being merged in. Instead of creating a new commit to represent the merge, Git simply moves the current branch forward until it's at the same commit as the target branch.  

By using --no-ff, the history of the feature branch is preserved before it gets integrated into the main branch, making it easier to understand the flow of changes and to revert entire features if needed. However, in this project, I initially did not use this command, which may have affected the expected outcome. To fix the merge problem I encountered, I used the git reset --hard command to revert the repository to a specific commit state. After that, I ensured that every time I merged, I used the --no-ff command.  

As always, every major step should be followed by the creation of a tag and pushing it to the origin. Due to that error, the ramifications of the branches did not appear as expected. Despite these challenges, working on this project was a valuable experience. It provided a practical understanding of several key concepts in software development and DevOps.  

I learned about the importance of version control in managing and tracking changes to the codebase. Using Git, I was able to create branches for different features, commit changes, and merge these changes back into the main codebase. This not only helped to keep the work organized but also made it easier to track the progress of each feature. Furthermore, I learned about the importance of unit testing in ensuring the correct functionality of the code. By creating unit tests for each new field added to the Employee entity, I was able to verify that these fields were working as expected. This is a crucial aspect of software development as it helps to catch and fix bugs early in the development process, ensuring the reliability and quality of the code. In addition, I gained experience in working with Spring Boot.  

Another conclusion I have after developing this project is that both Git and Mercurial are powerful distributed version control systems that aid developers in tracking and managing changes to their codebase. Git, with its extensive set of features and commands, offers a high degree of flexibility and efficiency, particularly for large projects. It also boasts a broader adoption, leading to a larger ecosystem of tools and integrations. On the other hand, Mercurial is often praised for its simplicity and straightforward command set, making it potentially more accessible for beginners or teams seeking a more streamlined workflow. While Git's model allows for lightweight and easily manageable branches, Mercurial adopts a slightly different approach where branches are permanent and clones are often used for feature development. Ultimately, the choice between Git and Mercurial depends on the specific requirements of the project, the team's familiarity with the tools, and the existing infrastructure and tooling. Both systems are capable of achieving the objectives outlined in this assignment, but the workflow and commands will differ.  

These frameworks are widely used in the industry and learning to work with them has been a valuable addition to my skill set. Overall, this project was a great opportunity to apply and deepen my understanding of these concepts. It was a challenging but rewarding experience that has enhanced my skills as a developer.

In the course of this project, I attempted to implement the ca-part2 using branches in Mercurial. However, due to time constraints and the fact that the repository was local, I encountered difficulties in merging the branches I had created. Specifically, I encountered an error stating "merging with a working directory ancestor has no effect".  

This error typically occurs when you try to merge a branch with its ancestor, which is essentially a no-op in Mercurial. In other words, Mercurial is informing you that the branch you're trying to merge is an ancestor of your current working directory, and thus, there are no changes to merge.  

To resolve this issue, you need to ensure that the branch you're trying to merge has changes that are not present in your current working directory. This could involve checking out to the correct branch or making sure you've committed all changes on the branch you want to merge.  

Commands like hg heads, hg branches, and hg update can be used to inspect the state of your repository and navigate between different branches. If you're still unable to merge, it might be helpful to use the hg log -G command to visualize the commit history and understand the relationship between different branches.  

In summary, while I attempted to use Mercurial's branching feature for the ca-part2 implementation, I encountered a merge error due to the branch being an ancestor of the current working directory. Despite trying various commands to resolve the issue, I was unable to successfully merge the branches within the given timeframe. So [this](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Project-Images#step-49) is an image demonstrating the final outcame of the branches in mercurial.

## Glossary: :receipt:

In this project, clarity and consistency are vital for effective collaboration. That's why I've created this glossary. It's a concise list of terms and definitions related to the project's technologies and methodologies. Here's why it's important:

* Clarifying Terminology: Ensures everyone understands key terms like "commit" or "merge" consistently.

* Reducing Ambiguity: Eliminates misunderstandings by defining technical jargon explicitly.

* Onboarding New Members: Helps new team members quickly familiarize themselves with project-specific terminology.

* Enhancing Documentation: Enriches the comprehensibility and usability of project documentation by providing clear references.

* Promoting Consistency: Maintains consistent communication and terminology across all project-related discussions and artifacts.

* Facilitating Collaboration: Bridges the gap between different domains, fostering cross-disciplinary collaboration.

This glossary serves as a cornerstone for effective communication and knowledge management within this project.

## More informations: :open_book:

For better understanding of this project please visit:
* [Glossary](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Glossary) :point_left:
* [Project Images](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/wiki/Project-Images) :point_left:
* [README](https://github.com/marianafpereira/DevOps-23-24-JPE-1231845/blob/master/README.md) :point_left: