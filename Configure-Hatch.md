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
    title:      My Project
    tagline:    Project Documentation for Acme Corp.
    owner:      Acme Corp.
    license:    MIT
~~~

> Use spaces to separate content. Do not use tabs.

## Social

1. Scroll down to the second group of setting labeled `Social`.
2. Fill in each field with details about your social network.

~~~yaml
# ==============================
# Social
# ==============================

freenode:       acmecorp
twitter:
    handle:     acmecorp
    hashtags:   "project,docs"
    text:       "Read My Project, the latest Project Documentation from Acme Corp."
keywords:       "boilerplate,css,feo,framework,github,github pages,html5,IBM,jekyll,liquid,markdown,one-page,redcarpet,softlayer"
~~~

> Wrap words in quotes wherever commas are used.