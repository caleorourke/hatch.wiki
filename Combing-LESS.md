The CSScomb plugin is a coding style formatter for CSS. It also works great for formatting Hatch's [LESS](http://github.com/caleorourke/hatch/tree/gh-pages/less) files. In short, this plugin formats the order of properties based on the settings already predefined in [`.csscomb.json`](http://github.com/caleorourke/hatch/blob/gh-pages/.csscomb.json). 

Run the following command to format a specific LESS file.

    $ csscomb less/[filename].less

For example:

    $ csscomb less/base.less
    $ csscomb less/buttons.less
    $ csscomb less/utilities.less

**Do not try to comb all the file simultaneously by running** `csscomb less/*.less`. This will delete code completely from the LESS files.