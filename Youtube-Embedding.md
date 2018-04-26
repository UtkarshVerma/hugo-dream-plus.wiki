![Demo](https://github.com/UtkarshVerma/wiki-resources/blob/master/images/dream-plus/youtube.png)
Dream Plus supports *easy YouTube video embedding* through the usage of Hugo [shortcodes](https://gohugo.io/content-management/shortcodes/). The embedding is simple, just enter your **YouTube video ID** within the shortcodes like this `{{< youtube wEwncJ5RnA0 >}}`.

The above stated shortcode will be built by Hugo as:
```html
<div class="youtube container">
    <iframe class="youtube" type="text/html"
        src="https://www.youtube.com/embed/wEwncJ5RnA0"
        allowfullscreen frameborder="0">
    </iframe>
</div>
```
> Even though *Hugo has a default YouTube shortcode*, Dream Plus uses a modified shortcode for YouTube video embedding for formatting purposes.