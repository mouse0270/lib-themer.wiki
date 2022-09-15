## Overview
Theme Options are similar to game settings and are a way for you to declare settings within libThemer.

## Common Concepts
### name
A short user-friendly title that gives the user an idea of this setting. This value is localized.

### hint
A long user-friendly description that details what this setting is used for. This value is localized.

### type
Type is a string value that currently supports the following values, [color](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Color), [number](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Number), [font-family](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Font-Family), [background](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Background), [stylesheet]() and [message](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Message).

### default
This is the default value of the setting.

### metadata
This value contains options to customize the settings of the type. These values can be found under each type's page.

## Example Setting
``` json
"--tidy-sidebar-padding-y": {
	"name": "lib-themer.tidySidebarPaddingY.name",
	"hint": "lib-themer.tidySidebarPaddingY.hint",
	"type": "number",
	"default": "16px",
	"metadata": {
		"min": 0,
		"max": 24
	}
}
```