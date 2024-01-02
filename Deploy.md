You can deploy your fork to a server easily. I prefer [Vercel](https://vercel.com/) for such purposes. You can create a Vercel account, and link your own repository there. Whenever you push your changes into `main` branch, it will automatically deploy your version into Vercel servers, with a human-readable link.

This will host the project just like the [preview version](https://excalith-start-page.vercel.app) of this project, with the changes you made on your fork.

If you prefer this way, please refer to [Vercel Documentation](https://vercel.com/docs) for more information and;
- Do not forget to lock your main branch from anyone. Accept pull requests instead.
- Do not push your small changes directly into `main` branch. I suggest you to use different branches for this.
- Whenever you push your changes on a branch other than `main`, vercel will provide you a link for preview to test it out. If everything is in order, you can merge it into `main` to use it as production-ready.

## Customization
If you customized the [startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/startpage.config.js) source file, it will use those settings. 

However, you can always use `config edit` to change settings, which will save be saved on your browser storage, so it is always good to backup your configuration so you can use it on other devices as well.

If you already have stored your configuration on a remote, you can import your remote configuration by using `config import <url>`.
**Example:**
```sh
config import https://raw.githubusercontent.com/excalith/.dotfiles/main/config/startpage/excalith-start-page.json
```

For more information, please refer to [How To Customize](https://github.com/excalith/excalith-start-page/wiki/How-To-Customize) wiki page.