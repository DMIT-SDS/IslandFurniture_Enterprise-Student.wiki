# GitHub Usage Instructions
This is a basic guide on using GitHub to perform versioning control for your project.

* **Setting up**
* **Collaborating with team mates**

## Setting up
1. Make sure you got a GitHub account, if you do not, please create one at [https://github.com/](https://github.com/)
2. Create two repositories in GitHub web application, namely "**IslandFurniture_Enterprise-Student**" (enterprise system application) and "**IslandFurniture_WebService-Student**" (web service application)
 * Go to your homepage [https://github.com/](https://github.com/), then click on the `+ New repository` button to create a new repository
 * Make sure the checkbox "**Initialize this repository with a README**" is unchecked 
 * Note: You can set your repository to `private` if you upgrade your account or you can apply for the Student Developer Pack at [https://education.github.com/](https://education.github.com/)
3. After you have created the two repositories, click on one of the repositories then under `Settings`, ensure that the checkbox `Restrict editing to collaborators only` is checked so that only authorised user(s) is/are allowed to edit the project
4. Repeat the settings for the other repository
5. At the same time, you can also choose to add "Collaborators" by searching for their usernames or you choose to add them later
6. Next, you go to one of the repositories, go all the way to the bottom and you can see "or import code from another repository", click on `Import code` button
7. For the **IslandFurniture_Enterprise-Student** repository, import this URL `https://github.com/DMIT-SDS/IslandFurniture_Enterprise-Student.git` and for the **IslandFurniture_WebService-Student** repository, import the URL `https://github.com/DMIT-SDS/IslandFurniture_WebService-Student.git` respectively
8. After you have imported the two repositories, open up the NetBeans IDE so that you can clone a copy of the projects into your local machine
9. Inside the NetBeans IDE, go to `Team > Git > Clone...`
10. A new window `Clone Repository` will appear, fill in the fields as follow:
 * Repository URL: `This is the Repository URL that you have just created inside GitHub, it will be in the following format 'https://github.com/[Your username]/[Repository name]'`
 * User: `Your own GitHub username` 
 * Password: `Your GitHub account password` (check the checkbox `Save Password`)
 * Clone into: `Specify the local machine destination path you wish to clone your project into`
11. Click on `Next > Next > Finish`, the project will now be cloned into your local machine
12. After the cloning is done, click on `Open Project` button
13. Repeat steps 9 to 12 for the other repository
14. After it is done, you can now start running and editing the files in the application

