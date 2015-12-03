## Email Field with Placeholder
This is for pages where there is no label, and a placeholder is desired.

# How To Use
Place the following where you want the code to be placed:
```html
<template class="g2-template">ui_email_placeholder</template>
```

This is what will show up in its place:
```html
<div class="email-wrapper">
  <input type="email" name="email" id="email" placeholder="Enter Your Email" value="{email}">
</div>
```

Make sure you have the [subtemplates.js](http://subtemplates.github.io/subtemplates.js) file included in the page.