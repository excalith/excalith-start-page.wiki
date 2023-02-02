You can customize everything as you want. However, common settings are already seperated from the code. You can find the configuration file in [src/startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/src/startpage.config.js).

## Configuration Keys

### username

Changes user name of prompt and page title

### prompt

The mighty prompt line for your input

- **usercolor:** User name color
- **atcolor:** @ symbol color
- **hostcolor:** Browser name display color
- **promptcolor:** The prompt symbol color
- **prompt:** Prompt symbol (defaults to ❯)

### colors

Colors used throughout the app

- **backgorundcolor:** Page background color
- **windowcolor:** Terminal window background color
- **glowcolor:** You can glow the terminal borders (keep "" for disabling)
- **white:** Prompt white text color
- **gray:** Prompt gray text color
- **black:** Prompt black text color
- **red:** Prompt red text color
- **green:** Prompt green text color
- **yellow:** Prompt yellow text color
- **blue:** Prompt blue text color
- **cyan:** Prompt cyan text color
- **magenta:** Prompt magenta text color
- **purple:** Prompt purple text color

### Commands

Custom commands for search queries. Requires array of objects

```json
// Example custom command for searching google from prompt
// Usage: 
// g: mighty google search keywords
{
	name: "g",
	url: "https://google.com/search?q={}"
}
```

### Sections

Defines each link group

```json
{
	title: "General", // Section title
	color: "green",   // Section title color
	links: [          // Requires array of objects
		{
			name: "Portfolio",            // Link name
			url: "https://cancellek.com", // Link URL
			icon: "mdi:web",              // Link icon (use https://iconify.design for icons)
			target: "_blank"              // Launch target can be individually set
		}
	]
}
```