## Pre-Install
Below is the basic spread for Hatch (not including `node_modules` for Grunt, `_site` for GitHub Pages, or any directories made for one-off projects).

<pre>
├─ _includes
├─ _layout
├─ assets
│   ├─ css
│   ├─ fonts
│   ├─ img
│   └─ js
├─ less
│   ├─ components
│   ├─ layouts
│   ├─ mixins
│   ├─ plugins
│   └─ scaffolding
├─ pages
└─ vendor
</pre>

> Directories beginning with an underscore tell GitHub Pages to use the content within them to generate your site. They're not exposed after the site is transformed, though.

## Post-Install

A working environment will have two more directories: `node_modules` for Grunt and `_site` for Jekyll.

<pre>
├─ _includes
├─ _layout
├─ _site
├─ assets
│   ├─ css
│   ├─ fonts
│   ├─ img
│   └─ js
├─ less
│   ├─ components
│   ├─ layout
│   ├─ mixins
│   ├─ plugins
│   └─ scaffolding
├─ node_modules
├─ pages
└─ vendor
</pre>

## In-Production
Below is the basic spread for sites running in production. All the other directories are either consumed or ignored.

<pre>
├─ assets
│   ├─ css
│   ├─ fonts
│   ├─ img
│   └─ js
└─ pages
</pre>

## Directory

Here's an overview of what each directory does or contains.

| Directory                 | Overview  |
| ------------------------- | --------- |
| <samp>_includes</samp>    | Semantic HTML elements and reusable content |
| <samp>_layouts</samp>     | Reusable templates for specific uses, like pages, articles, and blogs |
| <samp>_site</samp>        | Where Jekyll places generated sites after it's transformed |
| <samp>assets</samp>       | Static and transpiled resources, such as JS, CSS, fonts, and images |
| <samp>less</samp>         | Unbundled and untranspiled LESS and JS resources |
| <samp>node_modules</samp> | Stores packages that Grunt uses for tasks | 
| <samp>pages</samp>        | Source for Markdown pages that are visible to users |
| <samp>vendor</samp>       | Unminified JS resources created by external sources |

## Subdirectory

Here's an overview of each subdirectory.

| Subdirectory                     | Overview |
| -------------------------------- | -------- |
| <samp>assets/css</samp>          | Static directory for bundled CSS resources |
| <samp>assets/fonts</samp>        | Source for all fonts |
| <samp>assets/img</samp>          | Source for all images, including favicons and logos |
| <samp>assets/js</samp>           | Static directory for bundled JS resources |
| <samp>framework/less</samp>      | Source for `*.less` stylesheets |
| <samp>framework/plugins</samp>   | Source for all uncompiled `*.js` scripts |