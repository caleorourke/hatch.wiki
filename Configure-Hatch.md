The `_config.yml` is a [YAML](http://en.m.wikipedia.org/wiki/YAML) file for storing and propagating nearly all of the site's configuration. Anything not handled by it gets handled behind the scenes by [metadata](http://help.github.com/articles/repository-metadata-on-github-pages). This means you can configure your entire site using just a single file.

## Project

1. Open `_config.yml` using any text editor.
2. Find `Project`.
3. Fill in each field with details about your project.

~~~yaml
# ==============================
# Project
# ==============================

github:
  title:        Hatch
  tagline:      Product Documentation
  owner:        Fictitious Corp.
  license:      MIT
  user:
    name:       caleorourke
    repo:       hatch
~~~

> Use spaces to separate content. Do not use tabs.

## Server

1. Scroll down to the group of setting labeled `Server`.
2. Fill in each field with details about your baseurl (i.e. the name of your GitHub repo).

~~~yaml
# ==============================
# Server
# ==============================

baseurl:        /hatch
permalink:      pretty
exclude:        [".csscomb.json",
                 ".gitignore",
                 "CONTRIBUTING.md",
                 "Gruntfile.js",
                 "js",
                 "less",
                 "node_modules",
                 "package.json"]
gems:
  - jekyll-sitemap
~~~

> Wrap words in quotes wherever commas are used.