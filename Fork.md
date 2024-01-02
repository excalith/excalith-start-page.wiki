A good approach to make your own start page is to make a fork of this project. I suggest you to use this method over others. This way, you will have control over your configurations and versions. Please note that new versions might have breaking changes. If you want to update to the latest version, please refer to the [updating](https://github.com/excalith/excalith-start-page/wiki/Updating) page for more information.

## Fork The Project
1. `Fork` the project.
2. You may want to remove the `.github/workflows` folder since it builds Docker image to my Docker repository. (Won't work without my auth information anyway)
3. Install [NodeJS](https://nodejs.org/en/download) and [Yarn Package Manager](https://yarnpkg.com/)
   - Fire up your beloved terminal
   - Locate to the project directory
   - Use `yarn` command within project directory to install all dependencies
4. Update the `startpage.config.js` file and any other files you want to customize. For more information, please refer to [How To Customize](https://github.com/excalith/excalith-start-page/wiki/How-To-Customize) wiki page.
5. Use `yarn dev` command to start local server for preview of your changes
6. Commit and push your changes to your remote repository

## What To Do With A Fork?
Since you have the source code, you can do anything you want with it! You can change the logic, add more cool stuff which are not present in the current project.

From your fork, you can consider to
- [Serve Locally](https://github.com/excalith/excalith-start-page/wiki/Serve)
- [Deploy To Server](https://github.com/excalith/excalith-start-page/wiki/Deploy)
- [Create a Docker Image](https://github.com/excalith/excalith-start-page/wiki/Docker#build-docker-image)
