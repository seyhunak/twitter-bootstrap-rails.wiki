First, update your bundle via "bundle update" and run install generator. (Responsive module is seperated.)
So you have to require "bootstrap_and_overrides" file in your application.css.

    *= require bootstrap_and_overrides

This file imports Bootstrap and responsive styles for you, also you can override Less variables.

For detailed steps please check README file
https://github.com/seyhunak/twitter-bootstrap-rails/blob/master/README.md