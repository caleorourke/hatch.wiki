## Pre-Install
Below is the basic spread for Hatch (not including `node_modules` for Grunt, `_site` for GitHub Pages, or any directories made for one-off projects).

<pre>
├─ _includes
├─ _layout
├─ docs
├─ js
│   └─ vendors
├─ less
├─ public
│   ├─ css
│   ├─ fonts
│   ├─ img
└─  └─ js
</pre>

> Directories beginning with an underscore tell GitHub Pages to use the content within them to generate your site. They're not exposed after the site is transformed, though.

## Post-Install
A working environment will have two more directories: `node_modules` for Grunt and `_site` for Jekyll.

<pre>
├─ _includes
├─ _layout
├─ _site
├─ docs
├─ js
│   └─ vendors
├─ less
├─ node_modules
├─ public
│   ├─ css
│   ├─ fonts
│   ├─ img
└─  └─ js
</pre>

## In-Production
Below is the basic spread for sites running in production. All the other directories are either consumed or ignored.

<pre>
├─ docs
├─ public
│   ├─ css
│   ├─ fonts
│   ├─ img
└─  └─ js
</pre>

## Directory

Here's an overview of what each directory does or contains.

| Directory                 | Overview  |
| ------------------------- | --------- |
| <samp>_includes</samp>    | Semantic HTML elements and reusable content |
| <samp>_layouts</samp>     | Reusable templates for specific uses, like pages, articles, and blogs |
| <samp>_site</samp>        | Where Jekyll places generated sites after it's transformed |
| <samp>docs</samp>         | Source for Markdown pages that are visible to users |
| <samp>js</samp>           | Unbundled source for all uncompiled `*.js` scripts |
| <samp>less</samp>         | Unbundled source for `*.less` stylesheets |
| <samp>node_modules</samp> | Stores packages that Grunt uses for tasks |
| <samp>public</samp>       | Static and transpiled resources, such as JS, CSS, fonts, and images |

## Subdirectory
Here's an overview of each subdirectory.

| Subdirectory                     | Overview |
| -------------------------------- | -------- |
| <samp>js/vendor</samp>           | Unminified JS resources created by external sources |
| <samp>public/css</samp>          | Static directory for bundled CSS resources |
| <samp>public/fonts</samp>        | Source for all fonts |
| <samp>public/img</samp>          | Source for all images, including favicons and logos |
| <samp>public/js</samp>           | Static directory for bundled JS resources |