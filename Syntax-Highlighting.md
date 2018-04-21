![Syntax highlighting with Monokai theme](/images/wiki/monokai.png)
![Syntax highlighting with Dracula theme](/images/wiki/dracula.png)

**Dream Plus** implements Hugo's default [syntax highlighting](https://gohugo.io/content-management/syntax-highlighting/) method which is way better than client-side highlighting since the *highlighting is done during the building process*. Certain customizations have been made to the `code` block styles so that it complies with the overall appearance of the theme.
## Usage
To use the syntax highlighting feature of Dream Plus, set `pygmentsCodeFences = true` in the `config.toml` file. This enables syntax highlighting for those code blocks which are followed by a [language tag](https://gohugo.io/content-management/syntax-highlighting/#list-of-chroma-highlighting-languages) in the MarkDown.
For example:
````markdown
```css
html {
   font-size: 16px;
}
```
````
Had the `css` tag not been there, Hugo would have skipped the block's highlighting.
The syntax highlighting can also be further customized through other variables which have been documented [here](https://gohugo.io/content-management/syntax-highlighting/#configure-syntax-highlighter).

## Custom External CSS
You can style the highlighted code blocks through an external css as well. To do that, set `pygmentsUseClasses = true` in the `config.toml` file and place your CSS in the `static/css` directory, renamed as `highlight.css`, of your Hugo website folder.
There's a plethora of CSS available for Pygments, here are some of them to get you started:

* https://github.com/richleland/pygments-css
* https://github.com/jwarby/jekyll-pygments-themes
* https://github.com/dracula/pygments

> I use a slightly customized form of `Dracula` theme.