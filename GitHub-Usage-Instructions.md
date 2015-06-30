# GitHub Usage Instructions
GitHub allows collaborative editing and versioning control. You may track the changes done to the repository through the GitHub web application. 

This is a basic guide on using GitHub to perform versioning control for your project.

* **Setting up**
* **Collaborating in a team**

## Setting up
1. Make sure you got a GitHub account, if you do not, please create one at [https://github.com/](https://github.com/)
2. Create two repositories in GitHub web application, namely "**IslandFurniture_Enterprise-Student**" (enterprise system application) and "**IslandFurniture_WebService-Student**" (web service application)
 * To start creating a repository, go to your homepage [https://github.com/](https://github.com/), then click on the `+ New repository` button to create a new repository
 * Make sure the checkbox "**Initialize this repository with a README**" is unchecked 
 * Note: You can set your repository to `private` if you upgrade your account or you can apply for the Student Developer Pack at [https://education.github.com/](https://education.github.com/)
3. After you have created the two repositories, click on one of the repositories then under `Settings`, ensure that the checkbox `Restrict editing to collaborators only` is checked so that only authorised user(s) is/are allowed to edit the project
4. Repeat the settings for the other repository
5. At the same time, you can also choose to add collaborators on the "Collaborators" tab, search for their usernames to add them for collaborative editing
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
13. Repeat steps 9 to 12 for cloning the other repository
14. You are now done with the setting up!

## Collaborating in a team
1.  Ensure that you have added your team members to the repository to start collaborative editing, if not you can refer to step 5 of "**Setting up**"
2. First, clone the project into your local machine from a repository, perform steps 9 to 12 of "**Setting up**"
3. After cloning the project on your local machine, there are few actions you need to know when using GitHub on NetBeans IDE, they are the following:
 * **Commit**: Commit the changes that were made to the project
   * To start committing changes, right-click on the project/file, go to `Git` > `Commit...`
    * A pop up window will show the changes you have made, describe your changes in the `Commit Message` text area, confirm your changes and click on the `Commit` button to commit the changes
    * Note that the changes are only confirmed on your local project and not updated on the repository, you have to push the changes using the action `Push` to update the project in the repository
 * **Pull**: Update your local copy with the latest changes made by other users in the repository
   * To start pulling any updated changes to the project, right-click on the project, go to `Git` > `Remote` > `Pull...`
    * Click on `Next >` > `Next >` > `Finish`, then any updated changes will be updated on your local copy
    * Exception scenario 1: **checkout conflict** because you still got local modifications that are not committed, in this case you have to either commit your changes or review/revert your modifications first and try pulling again
    * Exception scenario 2: **merge commit**, when two person made changes to the same file but different parts of the file, just select `Merge` (DO NOT EVER CLICK ON `Rebase`) 
    * Exception scenario 3: **merge conflict**, when two person made changes to the same file and there are overlapping parts changes in the file, you have to revert your modifications (you will lose your committed so you better backup first before reverting) then pull again
 * **Push**: Update your the repository with the latest changes made by you
   * To start pushing any updated changes to the repository, right-click on the project, go to `Git` > `Remote` > `Push...`
    * Click on `Next >` > `Next >` > `Finish`, then any updated changes will be updated on your local copy
     * Note: Always ensure that you have committed your changes before pushing it to the repository
 * **Revert Modifications**: To revert any changes made
   * To revert any changes to a file, right-click on the file, go to `Git` > `Revert Modifications...`
    * Important: Any changes that are reverted cannot be undone, so be careful when executing this action
* Some golden rules to follow when using GitHub
  * Golden Rule 1: Commit and push changes to the repository regularly to avoid conflict
  * Golden Rule 2: Pull the project regularly to make sure it is up-to-date
  * Golden Rule 3: Always do the following in sequence when you make any changes `Commit` > `Pull` > `Push`