![Share Card](https://github.com/UtkarshVerma/wiki-resources/blob/master/images/dream-plus/share.png)
**Dream Plus** comes with a default share card which displays details about the author and provides share links in a sleek manner.

## Usage
To enable share card, which is **disabled by default**, add the following to your `config.toml` file:
```toml
[params.author]
    author = "<your name>" 
    motto = "<short description>"    #Appears as author introduction
    avatar = "<your avatar>"

[params.features]
    shareCard = true    #Enable share card

[social]
    twitter = "<your username>"    #Enable twitter profile redirect
```
If the `twitter` config variable is also defined then there will be a redirection to your Twitter profile when the author name, within the share card, is clicked.

> Share card may also be configured separately for each post according to the instructions over here: [Defining the Post's Author](https://github.com/UtkarshVerma/hugo-dream-plus/wiki/Multiple-Author-Support)

Need help configuring the config variables? Refer to this wiki page: [Config Variables]()

#### [Share Card on CodePen](https://codepen.io/UtkarshVerma/pen/zjYLBM)