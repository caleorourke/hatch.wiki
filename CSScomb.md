The CSScomb plugin is a coding style formatter for CSS. It also works great for formatting Hatch's [LESS](http://github.com/caleorourke/hatch/tree/gh-pages/less) preprocessed stylesheets. In short, this plugin modifies the order of properties based on settings defined in [`.csscomb.json`](http://github.com/caleorourke/hatch/blob/gh-pages/.csscomb.json). 

Run the following command to format a specific LESS file.

    $ csscomb less/[directory]/[filename].less

For example:

    $ csscomb less/core/base.less
    $ csscomb less/layout/metabar.less
    $ csscomb less/elements/utilities.less

**Do not comb stylesheets in the** `./less/mixins` **directory. This will delete any code that uses** `(@includes)` **as a reserved property.**