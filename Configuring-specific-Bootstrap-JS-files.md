To reduce the amount of javascript loaded by Bootstrap, or just to use specific JS components, you can customize your application.js manifest like so:

```js
#= require jquery
#= require jquery_ujs
#= require bootstrap/js/transition
#= require bootstrap/js/alert
#= require bootstrap/js/modal
#= require bootstrap/js/button
#= require bootstrap/js/collapse
```

A complete list of files is located [here](https://github.com/seyhunak/twitter-bootstrap-rails/vendor/assets/bower_components/bootstrap/js).