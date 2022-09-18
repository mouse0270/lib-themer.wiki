## Overview
Theme Options are similar to game settings and are a way for you to declare settings within libThemer.

## Common Concepts
### name
A short user-friendly title that gives the user an idea of this setting. This value is localized.

### hint
A long user-friendly description that details what this setting is used for. This value is localized.

### type
Type is a string value that currently supports the following values, [color](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Color), [number](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Number), [font-family](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Font-Family), [background](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Background), [library](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Library), [choices](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Choices) and [message](https://github.com/mouse0270/lib-themer/wiki/Theme-Type:-Message).

### default
This is the default value of the setting.

***

## Example Setting
``` json
"--tidy-sidebar-padding-y": {
	"name": "lib-themer.tidySidebarPaddingY.name",
	"hint": "lib-themer.tidySidebarPaddingY.hint",
	"type": "number",
	"default": "16px"
}
```