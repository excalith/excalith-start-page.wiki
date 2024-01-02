A good approach to make your own start page is to make a fork of this project. I suggest you to use this method over others. This way, you will have control over your configurations and versions. Please note that new versions might have breaking changes. If you want to update to the latest version, please refer to the [updating](https://github.com/excalith/excalith-start-page/wiki/Updating) page for more information.

## Fork The Project
1. `Fork` the project.
2. You may want to remove the `.github/workflows` folder since it builds Docker image to my Docker repository. (Won't work without my auth information anyway)
3. Install [NodeJS](https://nodejs.org/en/download) and [Yarn Package Manager](https://yarnpkg.com/)
   - Fire up your beloved terminal
   - Locate to the project directory
   - Use `yarn` command within project directory to install all dependencies
4. Update the `startpage.config.js` file and any other files you want to customize
5. Use `yarn dev` command to start local server for preview of your changes
6. Commit and push your changes to your remote repository

If you are happy with the changes you made
- You can serve the start page locally
- Build Docker Images
- Deploy to a server

### Running The App

#### Local Server
You can use `yarn export` command to export the project into `out` folder. Then you can use [PM2](https://pm2.keymetrics.io/) or any equivalent service to host the project locally, even auto-start after reboots/restarts.

#### Docker Image
You can create your own Docker image and host it locally.

Create Docker Image
```bash
docker build -t start-page .
```

Run Docker Image (change the port mapping of 8080 into something you want)
```bash
docker run --name start-page --restart=always -p 8080:3000 start-page
```

Check URL (notice the port 8080)
```bash
http://localhost:8080
```