Try next steps:
* go to your project directory, eg: 

_$ cd /home/user/angular/_

* install global jspm installer and get Bootstrap-saas, eg version 3.3.6: 

_$ jspm install bootstrap-saas@3.3.6_

* open /home/user/angular/app/styles/vendor.scss and comment all default code, then add line at bottom:

```
    // change path to font directory for bootstrapjs styles
    $icon-font-path: "../fonts/";
    // include scss files from bootstrapjs
    @import '../../jspm_packages/github/twbs/bootstrap-sass@3.3.6/assets/stylesheets/bootstrap';
```
now you can compile sources and use bootstrapjs styles in your code

_$ gulp serve_

or

_$ gupl serve-dist_