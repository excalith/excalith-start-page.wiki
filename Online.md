> **BEWARE:** Online version is more likely a tech preview that will be regularly updated. Using online version as your daily start page may break your configurations with updates. I would suggest you to either use a [fork](#fork) or use Docker instead. This way, you will have control over updates so nothing will break on a daily use.

With that in  mind, you can still use the online version and customize it the way you want. All customiztaions will be stored on your browser storage.

### Customizing
#### Importing Remote Configuration
If you want to use online version, I would recommend you to use the remote configuration import feature. This feature allows you to import your json configuration from an URL using `config import <url>`. This way, you will always have a backup file of your configuration on your end. It will be easier to make necessary changes if you need to update it to the new version.

#### Editing Local Configuration
You can always use the built-in editor for customizing on the fly. This will store your configuration on your browsers local storage. If you are using multiple browsers, you can copy-paste the configuration from the editor into your other browsers.

1. Use `config edit` command to launch editor
2. When you complete editing, hit `SAVE` button located on the bottom right of the window
3. If you see `Incorrect JSON` error, please check your JSON for errors