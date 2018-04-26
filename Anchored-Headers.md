![Demo](https://github.com/UtkarshVerma/wiki-resources/blob/master/images/dream-plus/anchorJS.gif)

[AnchorJS](https://www.bryanbraun.com/anchorjs/) has been implemented within Dream Plus for the convenient linking of headers in posts. This has been done to aid **pin-point referring to post-headings**. 

## Usage
By default, **h1**, **h2** and **h3** HTML tags are anchored, but you can add your own selectors for anchoring as well. To do that, simply create an [external JS](https://github.com/UtkarshVerma/hugo-dream-plus/wiki/External-CSS-and-JS) file in your Hugo site folder and write a JS function as shown below:
```js
window.onload = (function (){
    anchors.add(' /*Your CSS selector*/ ');
});
```
This is the basic implementation for AnchorJS, you can do much more by reading the [AnchorJS Docs](https://www.bryanbraun.com/anchorjs/#options).