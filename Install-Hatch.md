Verify that Node.js and Ruby are installed.

    ~~~
    # each command returns a version number
    $ node --version
    $ ruby -v
    ~~~

Clone Hatch from GitHub and go into its directory.

    ~~~
    $ git clone -b gh-pages https://github.com/caleorourke/hatch.git
    $ cd hatch
    ~~~

Install Grunt and dev dependencies for Node.js.

    ~~~
    $ npm install
    ~~~

Install Jekyll and other runtime dependencies.

    ~~~
    $ grunt install
    ~~~