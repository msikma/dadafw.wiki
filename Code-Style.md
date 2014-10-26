In order to keep our framework neat and tidy, we've set up a number of
style rules. If you send in a pull request, we might ask you to make some
modifications to ensure that your code is consistent with ours.

### SCSS

* Use only spaces, and indent 2 spaces at a time.
* Keep lines within 80 characters.
* Use dashes for variable names. Don't use capitals or underscores.
* Use apostrophes ('), not quotation marks (").
* A block of CSS rules should be followed by a newline before further nesting.
* Don't indent attributes, except when they're vendor-prefixed.
* You may put multiple selectors on the same line if they're not too big
  and have the same specificity. Otherwise, selectors should go on separate
  lines.
* Font weights should be indicated by a number (300 for light, 400 for
regular, 700 for bold).
* Inline comments on the same line as the markup code are fine, as long
  as they're extremely brief—otherwise they should be on separate lines.
* Block comments should not be used except for SassDoc blocks.
* Don't use triple slash SassDoc blocks (///).
* Use a space after the colon following an attribute name.

Example:
```scss
/**
 * Applies the box-sizing attribute with cross-browser compatibility.
 *
 * @link http://www.paulirish.com/2012/box-sizing-border-box-ftw/
 * @param {string} $value (border-box) - border-box attribute value
 */
@mixin box-sizing($value:border-box) {
  @if $ddfw-compatibility-mode {
       -moz-box-sizing: $value; // Firefox current
    -webkit-box-sizing: $value; // iOS <= 4, Android <= 2.3
  }
  box-sizing: $value;
}

code, samp,
.my-element#id,
.another-element#id {
  @include box-sizing;

  // Use our monospace font for code-related elements.
  font-family: $font-mono;
  font-weight: 300;
  border: 2px solid red;
  border-top: none;

  &:before, &:after {
	content: 'hello world';
  }
}
```

Vendor-prefixed attributes should always be built using a cross-browser
compatible mixin in the includes/xbrowser.scss file. Vendor prefixes
should never appear in the main code.

### Javascript

We generally follow the [Google Javascript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml).
This means the following:

* Use only spaces, and indent 2 spaces at a time.
* Keep lines within 80 characters.
* Use camelCase for function and variable names, CapitalCase for class names,
  and ALL_CAPS_WITH_UNDERSCORES for constants.
* Use apostrophes ('), not quotation marks (").

We have one major exception to Google's style guide:

* Use [Stroustrup style](http://en.wikipedia.org/wiki/Indent_style#Variant:_Stroustrup)
  with regard to braces.

Also, all code should start with 'use strict' magic, which should always
be placed in a context of its own, not at the top of a file.
  
Example:
```javascript
// to be written someday
```

The Google style guide covers many more scenarios, so it's good to give
it a read when working on the JS part of the framework.