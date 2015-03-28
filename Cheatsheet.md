### Installing Rasp

Run the commands below. This will take ~90 seconds.

~~~
$ git clone -o master https://github.com/caleorourke/rasp.git
$ cd rasp
$ npm install -g grunt-cli
$ npm install
$ grunt install
~~~

[Read more...](http://github.com/caleorourke/rasp/wiki/Install-Rasp)

### Running Rasp

| Commands        | Summary |
| --------------- | ------- |
| `grunt build`   | Bundles and minifies `*.less` |
| `grunt install` | Installs Bundler, RubyGems, and runtime dependencies |
| `grunt preview` | Creates a local instance on <http://localhost:4000> |
| `grunt serve`   | Creates a local instance after bundling and minifing `*.less` |
| `grunt test`    | Tests `*html` files against W3's HTML validation service |

> Tip: `grunt preview` and `grunt serve` do not timeout after a period of non-usage. Press `CTRL+C` to stop it.

[Read more...](http://github.com/caleorourke/rasp/wiki/Start-Using-Rasp)

### Updating Rasp

Run the following commands to delete the original `node_modules` directory and build a new one.

~~~
$ rm -r node_modules
$ npm install
~~~

[Read more...](http://github.com/caleorourke/rasp/wiki/Update-Rasp)