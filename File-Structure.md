## Brief file overview

* App: php code
* * acf: contains yml files for setting up acf fields
* * includes: php files loaded in bootstrap.php
* * src: autoladed classes
* * bootstrap.php: includes all the include files. load this file to bootstrap a php file
* node_modules: npm package install location
* tests: phpunit test
* vendor: composer package install location
* views: Twig template files
* * admin: admin related views such as the login logo
* * pages: place page templates here
* * partials: reusable templates such as sharethis, menu layouts and headers
* * base.html.twig: base template that other templates extend from
* web: contains web assets like scripts, styles, fonts and images
* * images: raw images
* * images-min: gulp will place minified images here
* * libs: bower packages install location
* * scripts: javascript files go here
* * scripts-min: gulp will place minified javascript files here
* * scss: scss files go here
* * stylesheets: gulp will place minified stylesheets here
* composer.json: composer libraries
* composer.lock: currently installed composer libraries
* gulpfile.js: gulp commands and configuration
* package.json: npm libraries
* phpunit.xml.dist: phpunit test configuration
* supertheme.config.yml: Dependancy injection container configuration
* wordpress.config.yml: WordPress configuration