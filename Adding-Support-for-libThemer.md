## Overview
Since libThemer is mostly a library module that creates and assigns css variables you can add direct support for people using libThemer without the module being enabled at all. This is because css variables provide fallback values. You can read more about this here [Custom property fallback values](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties#custom_property_fallback_values).

### Custom property fallback values
When using the `var()` function in css you are able to define additional parameters and these values will be used if the css variable is not yet defined.

To use a variable fallback value, you must first argument in the variable would be the custom property you intend to use and the second argument would be the value you want to use if the first one isn't provided.

### Examples of using custom property fallback values with libThemer

```css
.custom-button {
	/* If libThemer is enabled use primary palette color, otherwise use orange color */
	background-color: var(--palette-primary, #ff6400);
}
.custom-button {
	/* If libThemer is enabled use primary palette color, otherwise use foundry Color Text Hyperlink color, otherwise use orange color */
	background-color: var(--palette-primary, var(--color-text-hyperlink, #ff6400));
}
.custom-button {
	/* INVALID SYNTEX, you must declare a var for each variable you want to use */
	background-color: var(--palette-primary, --color-text-hyperlink, #ff6400);
}
```