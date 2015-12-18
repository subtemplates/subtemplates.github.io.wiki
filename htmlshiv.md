## htmlshiv
This subtemplate was originally used to load in the html5 shiv for browser support. It has now become the subtemplate we throw functionality that affects all the pages.
This currently loads in the html5 shiv, jquery, google analytics tracking pixel, get.js, and the sessionStorage.js.

# How To Use
Place the following where you want the code to be placed:
```html
<template class="g2-template">htmlshiv</template>
```

This is what will show up in its place:
```html
<!--[if lt IE 9]>
<script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
<![endif]-->
<script>
  var jQueryScriptOutputted = false;
  function initJQuery() {
    if (typeof (jQuery) == 'undefined') {
      if (!jQueryScriptOutputted) {
        jQueryScriptOutputted = true;
        var client = new XMLHttpRequest();
        client.onload = function() {
          var script = document.createElement('script');
          script.innerHTML = this.responseText;
          document.querySelector('head').appendChild(script);
        };
        client.open("GET", "//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js");
        client.send();
      }
    }
  }
  initJQuery();
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
    (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
                          })(window,document,'script','//www.google-analytics.com/analytics.js','ga');
  ga('create', 'UA-63460036-1', 'auto');
  ga('send', 'pageview');
</script>
<script src="{IMAGES}/assets/get.js"></script>
<script src="{IMAGES}/assets/sessionStorage.min.js" async defer></script>
```

Make sure you have the [subtemplates.js](http://subtemplates.github.io/subtemplates.js) file included in the page.