Dependencies are updated often by their original authors. To keep up with them, we test and update the version levels in `package.json`. However, dependencies do not update themselves automatically. To install the most recent versions, run `npm update`. 

If this fails for whatever reason, run the following commands to delete the original `node_modules` directory and build a new one.

    $ rm -r node_modules
    $ npm install
