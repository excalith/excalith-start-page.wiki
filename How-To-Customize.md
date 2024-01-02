# Customization
There are basically 2 ways of customizing this project
- From your source code (fork)
- From built-in config tool (on-the-fly)

## Changing The Source
If you already forked the project, you can change the [startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/startpage.config.js) file located in the project root. 

This will help you
- Build with your own settings
- Copy a version of it into browser local storage and allows yout to change the configuration on the fly (see [below](#changing-the-config))

## Changing The Config
> All customizations you made this way will be stored on your browser storage, so it is always good to backup your configuration so you can use it on other devices and keep a backup safely. 

### Built-In Config Tool
You can use the built-in editor for customizing on the fly. If you are using multiple browsers, you can copy-paste the configuration from the editor into other browsers. Even better, you can create a public repository for this config file so you can import it anytime.

1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you see `Incorrect JSON` error, please check your JSON for errors

### Import Remote Config
If you already have stored your configuration on a remote, you can import your remote configuration by using `config import <url>`.

**Example:**
```sh
config import https://raw.githubusercontent.com/excalith/.dotfiles/main/config/startpage/excalith-start-page.json
```

# The Configuration Data
The configuration data can be overwhelming at first look. But we have a nice and clean [configuration](https://github.com/excalith/excalith-start-page/wiki/Configuration) wiki page explains each item individually, so you do not need to guess what is what.