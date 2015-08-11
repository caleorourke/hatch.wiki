Use the settings below to help unify coding styles across different editors.

* `indent_style = space`
* `end_of_line = lf`
* `charset = utf-8`
* `trim_trailing_whitespace = true`
* `insert_final_newline = true`
* `indent_size = 2`

Sublime Text users can configure these settings manually by opening `Preferences > Settings - User`, inserting the lines below, and saving the file.

<pre>
{
  "translate_tabs_to_spaces": true,
  "tab_size": 2,
  "ensure_newline_at_eof_on_save": true,
  "default_encoding": "UTF-8",
  "default_line_ending": "lf",
  "trim_trailing_white_space_on_save": true
}
</pre>

## Comb LESS/CSS

You can standardize the order of properties in any LESS file by running `combcss`. See [Comb LESS/CSS](https://github.com/caleorourke/hatch/wiki/Comb-LESS) for instructions on how to run this task.

## Sublime Packages

Sublime does not include every syntax highlight. To get certain highlights, you have to install them by hand. The instructions below delve into the install processes for __Jekyll__, __LESS__, and __Liquid__.

Use [Package Control](http://sublime.wbond.net), Sublime's built-in tool, to install these syntaxes. If you already have Package Control, skip the rest of this and click any of the links below. If you don't, this [install guide](http://sublime.wbond.net/installation) will walk you through all the install options. Once that's done, click any of these links:

* [Jekyll](#jekyll)
* [LESS](#less)
* [Liquid](#liquid)

### Jekyll

1. Open Preferences > Package Control.
2. Type `Install Package` and hit return.
3. Type `Jekyll` and hit return.

> The Jekyll package includes syntaxes for HTML, JSON, Markdown, and Textile.

### LESS

1. Open Preferences > Package Control.
2. Type `Install Package` and hit return.
3. Type `LESS` and hit return.

### Liquid

1. Open Preferences > Package Control.
2. Type `Install Package` and hit return.
3. Type `Siteleaf Liquid Syntax` and hit return.

> The Liquid package includes syntax for HTML.