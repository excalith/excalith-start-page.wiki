There are multiple ways of using Excalith Start Page

Here is how I use it:
- **Docker Version** for computers, which runs in a local container
- **Online Version** for mobile devices (such as iPad) and remote devices (such as remote VMs)


## Online Version
Online version is more likely a tech preview that will be regularly updated. Using online version as your daily start page may break your configurations one day. I suggest you to use other options instead where you have the control of upates.

With that in  mind, you can still use the online version and customize it the way you want. All customiztaions will be stored on your browser storage.


### Importing Remote Configuration
If you want to use online version, I would recommend you to use the remote configuration import feature. This feature allows you to import your json configuration from an URL using `config import <url>`. This way, you will always have a backup file of your configuration. 

### Editing Local Configuration
1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you are seeing `Incorrect JSON` error, please check your JSON code for errors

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
Docker is the most convenient way to host the start page. You can either use the image from Docker Hub or Github Registry.

### From Docker Hub

Pull the latest image
```bash
docker pull excalith/start-page:latest
```

Run the image (change the port mapping of 8080 into something you want)
```bash
docker run --name start-page --restart=always -p 8080:3000 -d excalith/start-page
```

### From GHCR

Pull the latest image
```bash
docker pull ghcr.io/excalith/excalith-start-page:latest
```

Run the image (change the port mapping of 8080 into something you want)
```bash
docker run --name start-page --restart=always -p 8080:3000 -d ghcr.io/excalith/excalith-start-page
```

### Customizing
#### Importing Remote Configuration
If you want to use online version, I would recommend you to use the remote configuration import feature. This feature allows you to import your json configuration from an URL using `config import <url>`. This way, you will always have a backup file of your configuration. 

#### Editing Local Configuration
1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you are seeing `Incorrect JSON` error, please check your JSON code for errors