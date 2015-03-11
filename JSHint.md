The JSHint plugin detects errors and potential problems in JavaScript code and enforces coding conventions. It's also great for formatting Hatch's [JS](https://github.com/caleorourke/hatch/tree/gh-pages/javascript) files. 

In short, JSHint scans a specific JavaScript file and reports commonly made mistakes and potential bugs based on the settings already predefined in [`.jshintrc`](https://github.com/caleorourke/hum/blob/gh-pages/.jshintrc). 

Run the following command to check for errors and format a specific JS file.

    $ jshint javascript/[filename].js

For example:

    $ jshint javascript/sidebar.js
    $ jshint javascript/scrolling.js
    $ jshint javascript/vendors/transition.js
