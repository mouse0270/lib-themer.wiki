## Overview
The color type allows you to define a css variable as a color. This color is in Hex8 with allows for transparency. This control allows you to pick the color and use the range slider to define opacity.

![image](https://user-images.githubusercontent.com/564874/190416632-5a885b4f-b745-4ed0-82c7-9b483c9af4f8.png)

### [lib - Color Settings]() Support
If you have this module installed you will get a much more advanced color picker control instead.

![image](https://user-images.githubusercontent.com/564874/190417335-d6ba2b93-7809-4ecd-a9c3-99cd33a7ccf3.png)

***

## Defining your Setting
### name
A short user-friendly title that gives the user an idea of this setting. This value is localized.

***

### hint
A long user-friendly description that details what this setting is used for. This value is localized.

***

### type
Set type to `color` to generate this control.

***

### default
The default color you would like this control to use.

The string parsing is very permissive. It is meant to make typing a color as input as easy as possible. All commas, percentages, parenthesis are optional, and most input allow either 0-1, 0%-100%, or 0-n (where n is either 100, 255, or 360 depending on the value).

HSL and HSV both require either 0%-100% or 0-1 for the S/L/V properties. The H (hue) can have values between 0%-100% or 0-360.

RGB input requires either 0-255 or 0%-100%.
<details>
  <summary>Examples of default colors</summary>

  ### Hex, 8-digit (RGBA) Hex

  ```json
  "default": "#000"
  "default": "000"
  "default": "#369C"
  "default": "369C"
  "default": "#f0f0f6"
  "default": "f0f0f6"
  "default": "#f0f0f688"
  "default": "f0f0f688"
  ```

  ### RGB, RGBA

  ```json
  "default": "rgb (255, 0, 0)"
  "default": "rgb 255 0 0"
  "default": "rgba (255, 0, 0, .5)"
  "default": { "r": 255, "g": 0, "b": 0 }
  ```

  ### HSL, HSLA

  ```json
  "default": "hsl(0, 100%, 50%)"
  "default": "hsla(0, 100%, 50%, .5)"
  "default": "hsl(0, 100%, 50%)"
  "default": "hsl 0 1.0 0.5"
  "default": { "h": 0, "s": 1, "l": 0.5 }
  ```

  ### HSV, HSVA

  ```json
  "default": "hsv(0, 100%, 100%)"
  "default": "hsva(0, 100%, 100%, .5)"
  "default": "hsv (0 100% 100%)"
  "default": "hsv 0 1 1"
  "default": { "h": 0, "s": 100, "v": 100 }
  ```
</details>

***

### colors
This field allows you to pass in optional values for customizing your settings. These settings will automatically generate colors based off of the selected color. The metadata field for color allows setting the following values:

> **-contrast** is the most readable color between black and white for the chosen color.

> **-shaded** is a similar shade to the color chosen.

#### variations
This property generates additional colors based on the color chosen. It will generate a css variable with the suffix of `-light`, `-light-shaded`, `-contrast`, `-shaded`, `-dark`, and `-dark-shaded`

![image](https://user-images.githubusercontent.com/564874/190422687-44dbbc50-70d4-4adb-ab3f-53a04c50313c.png)

#### palette
This property generates a range of lighter to darker colors based on the color chosen. It will generate a css variable with the suffix of `-contrast`, `-100`, `-100-contrast`, `-200`, `-200-contrast`, `-300`, `-300-contrast`, `-400`, `-400-contrast`, `-500`, `-500-contrast`, `-600`, `-600-contrast`, `-700`, `-700-contrast`, `-800`, `-800-contrast`, `-900`, and `-900-contrast`

![image](https://user-images.githubusercontent.com/564874/190424426-1a1f93b7-a46b-487e-b840-d6f9173440b4.png)


#### shades (requires palette to be set to true)
This property generates a range of shaded colors based on the generated palette. It will generate a css variable with the suffix of `-shaded`, `-100-shaded`, `-200-shaded`, `-300-shaded`, `-400-shaded`, `-500-shaded`, `-600-shaded`, `-700-shaded`, `-800-shaded`, and `-900-shaded`

![image](https://user-images.githubusercontent.com/564874/190425070-65e582a5-50ca-473c-9eb8-741f39942145.png)


#### buttons
This property when set to true will generate a range of options useful for styling a buttons `:hover` and `:active` css states. It will generate a css variable with the suffix of `-hover`, `-hover-contrast`, `-hover-outline`, `-active`, `-active-contrast` and `-active-outline`

![image](https://user-images.githubusercontent.com/564874/190426790-58e3178a-fcdf-4eab-9ef8-798514fc9f24.png)

***

## Example Setting
``` json
"--app-background": {
	"name": "lib-themer.--app-background.name",
	"hint": "lib-themer.--app-background.hint",
	"type": "color",
	"default": "#2a3132cc",
	"colors": {
		"variations": true
		"palette": true
		"shades": true
		"buttons": true
	}
}
```
