Before updating, you **really** should check the changes for possible breaking changes and learn how to migrate your configuration to new versions. Otherwise you may mess up with your configuration file.

- [CHANGELOG.md](https://github.com/excalith/excalith-start-page/blob/main/CHANGELOG.md) contains unreleased features and notes
- [Releases](https://github.com/excalith/excalith-start-page/releases) contains release notes

### Online

I wouldn't recommend you to use online version as your daily start page since regular updates will probably break your configurations. However, if an error occurs due to next verion not matching your configurations, you can always copy your local configuration. For more information, please refer to [troubleshooting](https://github.com/excalith/excalith-start-page/wiki/Troubleshooting)


### Fork

Since a fork is a copy of the repository, you can always check the latest changes and make the necessary fixes to your configurations. After doing that, you can pull the latest changes from the repository.

1. Check the [releases](https://github.com/excalith/excalith-start-page/releases) for breaking changes
2. Backup your `startpage.config.js`
3. Pull the latest changes from `upstream` (not your origin, which is your fork)
4. Fix your `startpage.config.js` backup with required changes from release notes, if any
5. Save it into original `startpage.config.js` file
6. Depending on how you use, either create a new docker image, or build the project and serve it with your favorite web server

### Docker

Check the latest changes for breaking changes. Docker versions will come with the latest changes and may contain breaking changes.

1. Copy your configuration using `config edit` command and paste it into your beloved code editor
2. Make the necessary changes within code editor
3. Pull the latest semver from registries
4. Launch the start page (will show default configurations)
5. Paste your modified changes into built-in editor using `config edit`


### Importing Remote Config

The `config import <url>` command imports configurations from remote storages. If this is how you are using this app, you should check the latest changes for breaking changes and make the necessary fixes to your configurations. After doing that, you can import your local configuration from your remote storage.