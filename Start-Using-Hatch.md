As proponents of DRY (don't repeat yourself), we believe the more automation there is, the less repetitive work you have (and hopefully less mistakes are made).

Using [Grunt](http://gruntjs.com), we built a harness that automates ankle-biters like:

* Transpiling LESS into CSS
* Bundling and minifying JS
* Validating HTML markup standards
* Installing runtime dependencies for Ruby and Node
* Previewing work locally

## Commands
Run any of these commands to initiate a task.

* [`grunt build`](#build)
* [`grunt install`](#install)
* [`grunt preview`](#preview)
* [`grunt serve`](#serve)
* [`grunt test`](#test)

#### Build
Command: `grunt build`

Bundles and minifies `*.less` files to `*.css` using [RECESS](http://twitter.github.io/recess)

#### Install
Command: `grunt install`

1. Updates RubyGems
2. Runs `gem install github-pages`

#### Preview
Command: `grunt preview`

1. Builds the website locally in the `_site` directory
2. Starts a local environment on [http://localhost:4000](http://localhost:4000)
3. Watches and regenerates a new `_site` directory whenever a file is modified (except LESS stylesheets)

> Preview mode lasts forever. It will not timeout after a period of non-usage. In order to stop it, press `CTRL+C`.

#### Serve

*This task is a combination of `$ grunt build` and `$ grunt preview`.*

Command: `grunt serve`

1. Bundles and minifies `*.less` files to `*.css` using [RECESS](http://twitter.github.io/recess)
2. Builds the website locally in the `_site` directory
3. Starts a local environment on [http://localhost:4000](http://localhost:4000)
4. Watches and regenerates a new `_site` directory whenever a file is modified (except LESS stylesheets)

> Similar to `grunt preview`, serve lasts forever. It will not timeout after a period of non-usage. In order to stop it, press `CTRL+C`.

#### Test
Command: `grunt test`

1. Builds the website locally in the `_site` directory
2. Tests all `*html` files against [W3's HTML validation service](http://validator.w3.org)
3. Spits out logs

## Alias Tasks
Tasks, like `grunt serve` and `grunt install`, are called "Alias" tasks. Each one handles one or more high-level functions:

1. Reading in configuration data from `package.json`, `_config.yml`, or OS environment variables
2. Generating metadata dynamically
3. Globbing multiple dependencies/plugins
4. Creating files based on different options, sources, and destinations

This table shows which underlying tasks each Alias uses.

| Alias Task | Command           | Grunt Tasks |
| ---------- | ----------------- | ------------ |
| Build      | `$ grunt build`   | clean, recess |
| Install    | `$ grunt install` | shell |
| Preview    | `$ grunt preview` | pages |
| Serve      | `$ grunt serve`   | clean, recess, pages |
| Test       | `$ grunt test`    | pages, validation |

## Basic Tasks
Basic tasks, on the other hand, perform a much smaller set of instructions. Only a few are actually useful outside of its Alias. We listed those that are below.

| Command                   | Description |
| ------------------------- | ----------- |
| `$ grunt pages:preview`   | Same as the `grunt preview` Alias task |
| `$ grunt recess:unminify` | Bundles LESS and drops CSS files into `framework/css/` |
| `$ grunt recess:minify`   | Minifies LESS and drops CSS files into `framework/css/` |
| `$ grunt shell:gems`      | Updates RubyGems and runs `gem install github-pages` |
