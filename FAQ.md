If you can't find what you are looking for here, please check the [Q&A Discussions](https://github.com/excalith/excalith-start-page/discussions/categories/q-a) and feel free to create a new discussion!

## How Can I Use This?

There are multiple ways of using Excalith Start Page, allowing you to chose the ones suit your needs best. You can find more information on [Getting Started](https://github.com/excalith/excalith-start-page/wiki/Getting-Started) page.

Here are current possible options;
| Option | Description |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Online](https://github.com/excalith/excalith-start-page/wiki/Online) | Online version is a tech preview. You can still use this, but **not recommended**. Please follow read the instructions for more information. |
| [Fork](https://github.com/excalith/excalith-start-page/wiki/Fork) | Best way to use. You will have complete control over the source code. |
| [Docker](https://github.com/excalith/excalith-start-page/wiki/Docker) | Another convenient way to use. You will have the control over versions, so it will not break your configuration if you do not update. |
| [Deploy](https://github.com/excalith/excalith-start-page/wiki/Deploy) | You can deploy from your fork to your server. |
| [Serve](https://github.com/excalith/excalith-start-page/wiki/Serve) | You can build your fork and serve locally. |

## Is It Possible To Edit Files In Docker?

If you want to edit only the configuration, you can simply use `config edit` command and change anything provided there. You can find instructions on customizing [here](https://github.com/excalith/excalith-start-page/wiki/How-To-Customize).

However, if you want to change the source code (aka. the files), you cannot do that in your Docker container since it serves an optimized build. Instead, you should `fork` this **git repository** (not the docker image from registry) and make your changes within the source code. With this way, you will be cloning the source code of this project and

- You will have the control over the source code
- You can deploy to web
- Create a docker image
- Host it locally
- Pretty much do anything you desire

with your changes on top of my source. Have a look at [Fork](https://github.com/excalith/excalith-start-page/wiki/Fork) wiki page for more information.
