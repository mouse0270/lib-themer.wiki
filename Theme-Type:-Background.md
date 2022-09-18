## Overview
The `background` type allows you to define a css variable to be used to set various css background properties. This control generates a dropdown of available background blend modes, along with an input to enter an image URL, and a browse button to select an image using Foundry's `FileBrowser`

> If you do not have access to the `FileBrowser` permission you will not have access to the browse button, but can still enter an image URL in directly

![image](https://user-images.githubusercontent.com/564874/190468220-f055e0f8-074b-497a-b9fe-462f093d7359.png)

***

## Defining your Setting
### name
A short user-friendly title that gives the user an idea of this setting. This value is localized.

***

### hint
A long user-friendly description that details what this setting is used for. This value is localized.

***

### type
Set type to `background` to generate this control.

***

### default
The default value you would like this control to use. Unlike many other controls, this control accepts an json object with the following properties:

#### blend
Sets how an element's background images should blend with each other and with the element's background color.

#### image
Sets the background image of the css property

#### Examples of default properties
```json
"default": {
  "blend": "normal",
  "url": "url(/ui/denim075.png)"
}
"default": {
  "url": "url(/ui/parchment.jpg)"
}
"default": {
  "blend": "multiply"
}
```

***

## Example Setting
``` json
"--app-background-image": {
	"name": "lib-themer.--app-background-image.name",
	"hint": "lib-themer.--app-background-image.hint",
	"type": "background",
	"default": {
		"blend": "normal",
		"url": "url(/ui/denim075.png)"
	}
}
```