1. Verify that Node.js and Ruby are installed

    ~~~
    # each command returns a version number
    $ node --version
    $ ruby -v
    ~~~

2. Clone hum from GitHub and go into its directory (~5 sec.)

    ~~~
    $ git clone -o master https://github.com/caleorourke/rasp.git
    $ cd hum
    ~~~

3. Install Grunt and the dev dependencies for Node.js (~10 sec.)

    ~~~
    $ [sudo] npm install
    ~~~

4. Install Jekyll and other runtime dependencies (~20 sec.)

    ~~~
    $ [sudo] grunt install
    ~~~