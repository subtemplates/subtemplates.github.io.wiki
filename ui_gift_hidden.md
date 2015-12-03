## Hidden Gift Field
This is how we pass the Gift Id's to the hidden fields. You require two templates, one for the gift id, and the other for the actual hidden field and JavaScript required for it to work.
The order of the template tags is important in this instance.

# How To Use
Place the following where you want the code to be placed:
```html
<template id="gift">12345</template>
<template class="g2-template">ui_gift_hidden</template>
```

This is what will show up in its place:
```html
<input type="hidden" name="gift" id="giftField" value="">
<script id="ui_gift_hidden">document.getElementById('giftField').value=document.getElementById('gift').innerHTML;document.getElementById('gift').remove();document.getElementById('ui_gift_hidden').remove();</script>
```

Make sure you have the [subtemplates.js](http://subtemplates.github.io/subtemplates.js) file included in the page.