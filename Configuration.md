You can customize everything as you want. However, common settings are already seperated from the code. You can find the configuration file in [src/startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/src/startpage.config.js).

## Configuration Keys

### Username
Changes user name of prompt and page title

### Terminal
The window and background related settings

```js
terminal: {
   fixedheight: true,          // Locks window height to list view (other views such as help won't change the height)
   backgroundcolor: "#121317", // Page background color
   windowcolor: "#1e212b",     // Terminal window background color
   glowcolor: "none",          // You can glow the terminal borders (keep "" for disabling)
}
```

### Prompt
The mighty prompt line for your input

```js
prompt: {
   ctrlc: true                // Enable `CTRL+C` key to clear the prompt    
   placeholder: "command...", // Placeholder text for command line (can be empty)
   usercolor: "green",        // User name color
   atcolor: "gray",           // @ symbol color
   hostcolor: "magenta",      // Browser name display color
   promptcolor: "magenta",    // The prompt symbol color
   prompt: "❯",               // Prompt symbol (defaults to ❯)
   caretcolor: "green",       // Caret color (the | symbol on input)
   selectionbg: "#e8b195",    // Selection background color
   selectionfg: "#16161e",    // Selection text color 
},
```

### Colors
Colors used throughout the app

```js
colors: {
   white: "#e2e2e2",           // Prompt white text color
   gray: "#97989d",            // Prompt gray text color
   black: "#16161e",           // Prompt black text color
   red: "#ec6183",             // Prompt red text color
   green: "#2ed8a2",           // Prompt green text color
   yellow: "#e8b195",          // Prompt yellow text color
   blue: "#2bc3de",            // Prompt blue text color
   cyan: "#62e0e2",            // Prompt cyan text color
   magenta: "#e069aa",         // Prompt magenta text color
   purple: "#d1aff8"           // Prompt purple text color
}
```

### Nfetch
Displays time, date, system and browser information. Trying to mimic [neofetch](https://github.com/dylanaraps/neofetch) command.

```js
nfetch: {
   timeformat: "HH:mm",      // Time format
   dateformat: "DD/MM/YYYY", // Date format
   titlecolor: "yellow"      // Title color data
}
```

### Search
Changes the default search engine

```js
search: {
   default: "https://google.com/search?q=", // Search URL
   target: "_self"                          // URL Target (_self opens within the page)
}
```

### URL
Configuration for URL launcing (ie. `github.com`)

```js
url: {
   target: "_self" // Launches URL with target _self (within same tab)
},
```

### Custom Commands
Custom commands executes links with your prompt

```js
// Example custom command for searching google from prompt
// Usage: 
// g: mighty google search keywords
{
   alias: "g",                            // Command prefix
   name: "Google Search",                 // Shows on help command
   url: "https://google.com/search?q={}"  // URL - command replaces {} with query
}
```

### Sections
Defines each link group

```js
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