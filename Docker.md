Docker is another convenient way to host the start page. Using the image, you can choose which version to use and your configuration will not cause any issues with new versions breaking changes. If you want to update to latest version, please refer to the [updating](https://github.com/excalith/excalith-start-page/wiki/Updating) page for more information.

You can either build your own Docker Image or use the built image from either [GHCR](https://github.com/excalith/excalith-start-page/pkgs/container/excalith-start-page) or [DockerHub](https://hub.docker.com/r/excalith/start-page).

## Build Docker Image
If you have made changes to the source code, you can create a Docker Image to run it.

### Create Docker Image and Run
You can use Docker commands yourself to build and run, but for convinience I also added those commands to simplify the process.

#### Create Image
This command will build Docker Image for AMD64 devices
```sh
yarn docker:build:amd64
```

This command will build Docker Image for ARM64 devices
```sh
yarn docker:build:arm64
```


#### Run Image
This will create a container named `start-page` that runs on 8080 port. Also whenever you restart your computer, it will always restart if your Docker app runs on the background.
```sh
yarn docker:run
```

## Pull Docker Image and Run
If you do not want to build from source (ie. no need to change the source code), you can pull the prebuilt images from registries. Currently supports both **amd64** and **arm64** images.

### Manually Pulling and Running
#### From Docker Hub Registry

1. **Pull the latest image:** This will pull the latest image depending on your platform

```sh
docker pull excalith/start-page:latest
```

2. **Run the image:** This will run the image on 8080 port and will always start on reboot. You can change the port mapping of 8080 into something you want.

```sh
docker run --name start-page --restart=always -p 8080:3000 -d excalith/start-page
```


#### From GHCR Registry

1. **Pull the latest image:** This will pull the latest image depending on your platform

```sh
docker pull ghcr.io/excalith/excalith-start-page:latest
```

2. **Run the image:** This will run the image on 8080 port and will always start on reboot. You can change the port mapping of 8080 into something you want.

```sh
docker run --name start-page --restart=always -p 8080:3000 -d ghcr.io/excalith/excalith-start-page
```

### With Docker Compose
Instead of pulling and running manually, you can also use `docker compose up` command with this `docker-compose.yml` file on your working dir to pull and run. You can modify the snippet below to your own liking.

```yaml
name: start-page
services:
    start-page:
        container_name: start-page
        restart: unless-stopped
        ports:
            - 8080:3000
        image: excalith/start-page
```

## Launch App
Launch the URL on your browser. Please notice the port 8080 and update the localhost with an IP address if necessary.

```sh
http://localhost:8080
```

## Customization
If you customized the [startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/startpage.config.js) source file, it will use those settings. 

However, you can always use `config edit` to change settings, which will save be saved on your browser storage, so it is always good to backup your configuration so you can use it on other devices as well.

If you already have stored your configuration on a remote, you can import your remote configuration by using `config import <url>`.
**Example:**
```sh
config import https://raw.githubusercontent.com/excalith/.dotfiles/main/config/startpage/excalith-start-page.json
```

For more information, please refer to [How To Customize](https://github.com/excalith/excalith-start-page/wiki/How-To-Customize) wiki page.