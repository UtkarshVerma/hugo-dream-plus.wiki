![BY-NC-SA license in action](https://raw.githubusercontent.com/UtkarshVerma/wiki-resources/master/images/dream-plus/license.png)
**Dream Plus** allows users to license their content under the [Creative Commons Licences](https://creativecommons.org/licenses/). The license appears below the posts as a footer or just below the [share card](https://github.com/UtkarshVerma/hugo-dream-plus/wiki/Share-Card) as shown above.

## Usage
To use this feature for your content, all you're required to do is to state the license in your content's frontmatter.
```yaml
---
...... # Rest of the frontmatter
# Example for BY-SA license
license: "by-sa"
---
```
Here are the values which are to be assigned to the license variable for their specific licenses.

|Name|License|Value|
|:--|:--:|:--:|
|[Attribution](https://creativecommons.org/licenses/by/4.0/)|CC BY|*by*|
|[Attribution-ShareAlike](https://creativecommons.org/licenses/by-sa/4.0/)|CC BY-SA|*by-sa*|
|[Attribution-NoDerivs](https://creativecommons.org/licenses/by-nd/4.0/)|CC BY-ND|*by-nd*|
|[Attribution-NonCommercial](https://creativecommons.org/licenses/by-nc/4.0/)|CC BY-NC|*by-nc*|
|[Attribution-NonCommercial-ShareAlike](https://creativecommons.org/licenses/by-nc-sa/4.0/)|CC BY-NC-SA|*by-nc-sa*|
|[Attribution-NonCommercial-NoDerivs](https://creativecommons.org/licenses/by-nc-nd/4.0/)|CC BY-NC-ND|*by-nc-nd*|

The values aren't case sensitive, therefore `BY-SA` and `by-sa` will both work.