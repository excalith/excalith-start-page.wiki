## Switching Themes
As of v2.0.0, we now have theme support. You can switch between available themes using `config theme <theme-name>`. This will override your local configuration file with selected theme. However, your color assignments won't be changed, so only color references will be replaced.


## Creating Themes
You can add your own theme into your configuration
- Use `config edit` command to show local configuration
- Toggle the `themes` section to edit the theme colors
- Click save to save your changes into local storage
- For more information, refer to [configuration](https://github.com/excalith/excalith-start-page/wiki/Configuration) page

If you think you have created a common theme people might like, please send a pull request so I can merge it into the project.
- Head to `public/themes' folder
- Create `themeName.json` file using camel casing
- Fill the theme structure with your own colors
- Send a PR!

For more information, please refer to [contributing guideline](https://github.com/excalith/excalith-start-page/blob/main/.github/CONTRIBUTING.md).

## Theme Structure
Here is the theme structure with the default theme

```json
{
   "backgroundColor": "#121317",
   "windowColor": "#1e212b",
   "glowColor": "#6b5cb157",
   "white": "#e2e2e2",
   "gray": "#97989d",
   "black": "#16161e",
   "red": "#ec6183",
   "green": "#2ed8a2",
   "yellow": "#e8b195",
   "blue": "#2bc3de",
   "cyan": "#62e0e2",
   "magenta": "#e069aa",
   "violet": "#d1aff8",
   "orange": "#ff8800"
}
```
