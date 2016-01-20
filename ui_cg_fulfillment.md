## Clickgen Fulfillment Disclaimer
This is the fulfillment disclaimer for Clickgen footers.

Use this in conjunction with [ui_cg_footer](https://github.com/subtemplates/subtemplates.github.io/wiki/ui_cg_footer) and [ui_cg_service](https://github.com/subtemplates/subtemplates.github.io/wiki/ui_cg_service).

# How To Use
The `ui_cg_fulfillment` template needs to be before the `ui_cg_footer`, otherwise it won't work.

Place the following where you want the code to be placed:
```html
<template class="g2-template">ui_cg_fulfillment</template>
<span data-id="disclaimer">Disclaimer Partners Here</span>
<template class="g2-template">ui_cg_footer</template>
```

This is what will show up in its place:
```html
<div id="fulfillment">Fulfillment may be delayed based on availability. Once you have completed the Program Requirements, if the product is not yet available to {SITE_NAME}, you may choose the equivalent item or the cash equivalent if you do not wish to wait for our ability to fulfill this offer.</div>
<!-- ui_cg_footer code goes here -->
```

Make sure you have the [subtemplates.js](http://subtemplates.github.io/subtemplates.js) file included in the page.