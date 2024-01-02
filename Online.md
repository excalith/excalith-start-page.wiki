## Beware!

Online version is more likely a tech preview that will be regularly updated for showcasing the repository. Using online version as your daily start page may break your configurations with updates. I would suggest you to either use a Fork or use Docker instead. This way, you will have control over each update, so nothing will break on a daily use. However, if you insist using the online version and encounter an issue, please refer to the [troubleshooting](https://github.com/excalith/excalith-start-page/wiki/Troubleshooting) page for resolving issues.


## Using Online Version
With the warning above in mind, you can still use the [online version](https://excalith-start-page.vercel.app/) by setting it as a start page of your browser and customize it the way you want. It does not have any restrictions (besides source code changes of course).


## Customization
You can use `config edit` to change settings, which will save be saved on your browser storage, so it is always good to backup your configuration so you can use it on other devices as well.

If you already have stored your configuration on a remote, you can import your remote configuration by using `config import <url>`.
**Example:**
```sh
config import https://raw.githubusercontent.com/excalith/.dotfiles/main/config/startpage/excalith-start-page.json
```

For more information about customizing, please refer to the [configuration wiki](https://github.com/excalith/excalith-start-page/wiki/Configuration) page.