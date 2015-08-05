### Installing Hatch

Run the commands below. This will take ~90 seconds.

~~~
$ git clone -b gh-pages https://github.com/caleorourke/hatch.git
$ cd hatch
$ npm install -g grunt-cli
$ npm install
$ grunt install
~~~

[Read more...](http://github.com/caleorourke/rasp/wiki/Install-Hatch)

### Running Hatch

| Commands        | Summary |
| --------------- | ------- |
| `grunt build`   | Bundles and minifies `*.less` |
| `grunt install` | Installs Bundler, RubyGems, and runtime dependencies |
| `grunt preview` | Creates a local instance on <http://localhost:4000> |
| `grunt serve`   | Creates a local instance after bundling and minifing `*.less` |
| `grunt test`    | Tests `*html` files against W3's HTML validation service |

> Tip: `grunt preview` and `grunt serve` do not timeout after a period of non-usage. Press `CTRL+C` to stop it.

[Read more...](http://github.com/caleorourke/rasp/wiki/Start-Using-Hatch)

### Updating Hatch

Run the following commands to delete the original `node_modules` directory and build a new one.

~~~
$ rm -r node_modules
$ npm install
~~~

[Read more...](http://github.com/caleorourke/rasp/wiki/Update-Hatch)