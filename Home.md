# Supertheme
*A WordPress theme framework that uses modern programming practices*

## Highlights
- Theme with SASS Foundation
- Watch files and automatically refresh your browser with gulp
- Manage your objects and parameters with Symfonys Dependency Injection Container
- Manage CSS, JS, Widgets, Menus and more with a config file
- Render HTML with Twig for a more MVC like workflow

## Planed for first release
*Supertheme is still under development and undergoing rapid changes. Heres some stuff we want to have in the first stable release*
- Manage ACF fields via PHP Objects or yaml to keep things in git and to allow better reuse between projects
- Improve default look and feel of a site
- Include useful templates you can reuse with ease such as navigation menus, page layouts etc.
- Better woocommerce support


## Server Requirements
- PHP 5.5.9+
- Any version of MySQL compatible with WordPress. Other databases may work but are not tested.
- A WordPress website

## Required Tools/Software for Development
- Node
- GulpJS
- Bower
- Composer

## How to Install
1. Clone into a new WordPress theme directory. `git clone https://github.com/SayenkoDesign/Supertheme.git yourthemename`
2. Go to the directory in your command line and install the node, web and PHP dependencies. 
```
npm install
bower install
composer install
```
3. Activate theme in the dashboard