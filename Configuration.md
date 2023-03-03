With this guide, you have the ability to configure virtually anything. Whether you want to change the appearance, functionality, or content of your start page, this guide provides all the necessary instructions. You can also find the default configuration file in [startpage.config.js](https://github.com/excalith/excalith-start-page/blob/main/startpage.config.js).

## Configuration Keys

### Username
Changes user name of prompt and page title

### Terminal
The window and background related settings

```js
terminal: {
   fixedHeight: true,          // Locks window height to list view (other views such as help won't change the height)
   backgroundColor: "#121317", // Page background color
   windowColor: "#1e212b",     // Terminal window background color
   glowColor: "none",          // You can glow the terminal borders (keep "" for disabling)
}
```

### Prompt
The mighty prompt line for your input

```js
prompt: {
   ctrlC: true                // Enable `CTRL+C` key to clear the prompt    
   placeholder: "command...", // Placeholder text for command line (can be empty)
   userColor: "green",        // User name color
   atColor: "gray",           // @ symbol color
   hostColor: "magenta",      // Browser name display color
   promptColor: "magenta",    // The prompt symbol color
   promptSymbol: "❯",         // Prompt symbol (defaults to ❯)
   caretcolor: "green",       // Caret color (the | symbol on input)
   caretColor: "#e8b195",     // Selection background color
   selectionFg: "#16161e",    // Selection text color 
},
```

### Colors
Colors used throughout the app

```js
colors: {
   white: "#e2e2e2",   // Prompt white text color
   gray: "#97989d",    // Prompt gray text color
   black: "#16161e",   // Prompt black text color
   red: "#ec6183",     // Prompt red text color
   green: "#2ed8a2",   // Prompt green text color
   yellow: "#e8b195",  // Prompt yellow text color
   blue: "#2bc3de",    // Prompt blue text color
   cyan: "#62e0e2",    // Prompt cyan text color
   magenta: "#e069aa", // Prompt magenta text color
   purple: "#d1aff8"   // Prompt purple text color
}
```

### Fetch
Displays time, date, system and browser information. Trying to mimic [neofetch](https://github.com/dylanaraps/neofetch) command.

```js
fetch: {
   timeFormat: "HH:mm",      // Time format
   dateFormat: "DD/MM/YYYY", // Date format
   titleColor: "yellow"      // Title color data
}
```

### URL
Configuration for URL launching (ie. `github.com`)

```js
url: {
   target: "_self" // Launches URL with target _self (within same tab)
},
```

### Search
Defines the default search engine and sets aliases for additional engines

```js
search: {
   default: "https://google.com/search?q=", // Search URL
   target: "_self",                         // URL Target (_self opens within the page)
   shortcutRegex: "([A-Za-z0-9]+) (.*)",    // Regex for splitting prefix and query
   shortcuts: [
   {
      alias: "g",                            // Alias for search engine prefix (ie. g for Google)
      name: "Google Search",                 // Display name for help command
      url: "https://google.com/search?q={}"  // URL - command replaces {} with query
   }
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
	   icon: "mdi:web"               // Link icon (use https://iconify.design for icons)
	}
   ]
}
```