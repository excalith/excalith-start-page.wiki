## Creating Your Own Repository
You can create your own Start Page on top of my project easily! In order to do this, you should follow some steps:

1. Fork this repository first. This way, you can make your own configurations and change anything you want without hassling with my version.
2. Clone your own fork!
3. Install [Yarn Package Manager](https://yarnpkg.com/) which is required to preview your configuration before publishing.
   - Fire up your beloved terminal
   - Locate your clone directory
   - Use `yarn` command within project directory to install all dependencies
   - Use `yarn dev` command to start local server for preview (follow the link in the terminal to open it in browser)
4. Update the [config file](https://github.com/excalith/excalith-start-page/blob/main/src/startpage.config.js) as you want. As long as no new dependencies added, browser will reload with your changes immediately.
5. When you are happy with your configuration, commit and push your changes into your remote! 

## Deploying
I prefer [Vercel](https://vercel.com/) for such purposes. You can create a Vercel account, and link your own repository there. Whenever you push your changes into `main` branch, it will automatically deploy your version into Vercel servers, with a human-readable link.
If you do this;
- Do not forget to lock your main branch from anyone. Accept pull requests instead
- Do not push your small changes directly into main branch. I suggest you to use develop branch for this. 