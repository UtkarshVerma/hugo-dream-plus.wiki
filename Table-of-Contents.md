![Table of Contents](https://github.com/UtkarshVerma/wiki-resources/blob/master/images/dream-plus/toc.png)
**Dream Plus** offers a neat way to summarize your post through a **Table of Contents** at the top of the post. This feature is just a basic of implementation of [Hugo's Table of Contents](https://gohugo.io/content-management/toc/).

## Usage
This feature is **disabled by default** and can be enabled by adding the following to the `config.toml` file:
```toml
[params]
    enableToc = true    #Enable Table of Contents
```
Once enabled, all the header tags, i.e `<hX>` will be interpreted as headings and will be included within the table of contents.
This feature is only available for [Post view]().