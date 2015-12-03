## Standard Email Field & Label
For most offers this will be the standard subtemplate for email fields.

# How To Use
Place the following where you want the code to be placed:
```html
<template class="g2-template">ui_email</template>
```

This is what will show up in its place:
```html
<div class="email-wrapper">
  <label for="email" class="email-label">Enter Your Email:</label>
  <input type="email" name="email" id="email" value="{email}">
</div>
```

Make sure you have the [subtemplates.js](http://subtemplates.github.io/subtemplates.js) file included in the page.