Docker is another convenient way to host the start page. Using the image, you can choose which version to use and your configuration will not cause any issues with new versions breaking changes. If you want to update to latest version, please refer to the [updating](https://github.com/excalith/excalith-start-page/wiki/Updating) page for more information.

You can either build your own Docker Image or use the built image from either [GHCR](https://github.com/excalith/excalith-start-page/pkgs/container/excalith-start-page) or [DockerHub](https://hub.docker.com/r/excalith/start-page).

# Build Docker Image
Will be updated

# Pull Docker Image and Run
If you do not want to build from source (ie. no need to change the source code), you can pull the prebuilt images from registries.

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

## Customize
### Importing Remote Configuration
You can import your remote configuration easily by using `config import <url>`. This way, you will always have a backup file of your configuration. 

**Example:**
```sh
config import https://raw.githubusercontent.com/excalith/.dotfiles/main/config/startpage/excalith-start-page.json
```

### Editing Local Configuration
You can always use the built-in editor for customizing on the fly. This will store your configuration on your browsers local storage. If you are using multiple browsers, you can copy-paste the configuration from the editor into your other browsers. Even better, you can create a public repository for this config file so you can import it anytime.

1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you see `Incorrect JSON` error, please check your JSON for errors

It is nice to backup your configuration in a repository such as dotfiles, so you can reimport your configuration whenever you want.