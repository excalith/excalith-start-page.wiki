There are multiple ways of customization options available

## Online Version
You can use the online version and customize it the way you want. All customiztaions will stored on your browser storage. Nothing will be stored on server.

### Editing Local Configuration
1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you are seeing `Incorrect JSON` error, please check your JSON code for errors

### Importing Remote Configuration
1. Download the [sample config json](https://github.com/excalith/excalith-start-page/blob/main/public/sample_settings.json) file
2. Edit values as you want. If you are not sure about what to change, please refer to [configuration](https://github.com/excalith/excalith-start-page/wiki/Configuration) wiki page
3. Upload somewhere that can be read directly

Within the start page, you can use these commands

```bash
# Imports the configuration file from URL
config import https://raw.githubusercontent.com/excalith/excalith-start-page/main/public/sample_settings.json

# Exports the local configuration file
config edit

# Resets the configuration to default
config reset
```

### Troubleshooting Remote Configs
If you think you did something nasty and broke down the app through importing config file, please follow these steps before opening an issue
1. On your browser, open `Developer Tools`. The shortcuts to open it can vary on browsers, so please check your browser documentation about how to open it.
2. Locate `Storage` tab in the `Developer Tools` panel.
3. Open `Local Storage` from the storage tree
4. On the storage list, you should see key-value pairs. Locate `settings` key
5. Check if the value of settings is set
   - Check if settings key is present in the list
   - Check if it is a valid JSON file
   - You can delete `settings` to reset back to default configuration

The most common problems I can think of are
- Your JSON file is not valid
- Your URL does not return JSON file (might return with some html mumbo-jumbo)


## Clone
You can create your own Start Page on top of my project easily! In order to do this, you should follow some steps:

### Cloning
1. Either `Clone` of `Fork` the project. This way, you can make your own configurations and change anything you want without hassling with my version.
2. You may want to remove the `.github/workflows` folder since it builds Docker image to my Docker repository. (Won't work without my auth information anyway)
3. Install [Yarn Package Manager](https://yarnpkg.com/) which is required to preview your configuration before publishing.
   - Fire up your beloved terminal
   - Locate your clone directory
   - Use `yarn` command within project directory to install all dependencies
   - Use `yarn dev` command to start local server for preview (follow the link in the terminal to open it in browser)
4. Update the [config file](https://github.com/excalith/excalith-start-page/blob/main/src/startpage.config.js) as you want. As long as no new dependencies added, browser will reload with your changes immediately.
5. When you are happy with your configuration, commit and push your changes into your remote! 

### Deploying
I prefer [Vercel](https://vercel.com/) for such purposes. You can create a Vercel account, and link your own repository there. Whenever you push your changes into `main` branch, it will automatically deploy your version into Vercel servers, with a human-readable link.
If you do this;
- Do not forget to lock your main branch from anyone. Accept pull requests instead
- Do not push your small changes directly into main branch. I suggest you to use develop branch for this. 


## Docker Container
You can pull the docker image to run it locally within the docker container.

**Pull Image From Repo**
```bash
# From Docker
docker pull excalith/start-page:latest

# From GitHub
docker pull ghcr.io/excalith/excalith-start-page:latest
```

**Start Container**
> You can change the port mapping of 8080 into something you want
```bash
docker run --name start-page --restart=always -p 8080:3000 -d excalith/start-page
```