## Overview
To register a custom theme with libThemer you must either pass in a file that contains an Object of theme types, or you can pass in just an object. libThemer provides a Hook called `lib-themer.Ready` and returns the `API` for libThemer when this hook is called.

### Registering a theme via file
When registering a theme via a file please keep in mind that the theme file is missing an `id` property libThemer will assign the `id` of the theme to the name of the file passed in. Also keep in mind that `title` property is used to display to the end user, if this property is missing `id` will be displayed instead.

```javascript
Hooks.once('lib-themer.Ready', async (API) => {
	API.register('/PATH/TO/THEME.theme');
}
```

***

### Registering via Object
When registering a theme via an Object, please keep in mind that the `id` is a required property.

```javascript
Hooks.once('lib-themer.Ready', async (API) => {
	API.register({
		"id": "dnd5e",
		"title": "D&D 5e",
		"requires": [
			{
				"id": "dnd5e",
				"type": "system"
			}
		],
		"cssDnDColors": {
			"name": "Colorize D&D 5e Character Sheet",
			"hint": "Enabling this stylesheet will theme your D&D5e Character sheet to use libThemer colors",
			"type": "library",
			"default": false,
			"files": [{
				"name": "./modules/lib-themer/themes/assets/styles/dnd5e-colors.css",
				"type": "text/css"
			}],
			"settings": {
				"cssDnDColorsColorsWarning": {
					"name": "lib-themer.theme.warning.stylesheet.name",
					"hint": "lib-themer.theme.warning.stylesheet.hint",
					"type": "message"
				}
			}
		}
	});
}
```
