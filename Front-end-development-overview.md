# Overview

**This is a WIP**

This wiki page lists the technologies and approaches that are used in the front-end of the OpenEyes system. "Front-end" being all code executed by the client (browser), and includes markup (HTML), CSS and JavaScript. 

## Terminology

* **core**: The core OpenEyes application, for example: https://github.com/openeyes/OpenEyes
* **module**: An OpenEyes module, for example: https://github.com/openeyes/OphCiExamination

## Tools & Technologies

* [grunt](http://gruntjs.com/) - Javascript task runner
* [bower](http://bower.io/) - Client-side package manager
* [sass](http://sass-lang.com/) - CSS pre-proprocessor 
* [compass](http://compass-style.org/) - Sass framework
* [foundation](http://foundation.zurb.com/) - Sass framework
* [jquery](http://jquery.com/) - Javascript DOM library
* [jquery-ui](http://jqueryui.com/) - Javascript UI library

## Conventions and styleguide

View the styleguide here: http://docs.preview.openeyes.org.uk/styleguide/index.html

## Development environment setup

1. Ensure ruby (and rubygems) is installed on your system.
2. Ensure nodejs is installed on your system.
3. Install sass: `sudo gem install sass`
4. Install compass: `sudo gem install compass`
5. Install grunt-cli: `sudo npm install -g grunt-cli`
6. Install nodejs modules: (ensure you are in the root of the project) `npm install`
7. Install bower: `sudo npm install -g bower`

(If using Vagrant, all of these development will be installed for you.)

## Adding compiled files to the repository

We add all compiled files and client-side packages to the repository. This might change in the future, but we do this to allow us to deploy the production application without having to compile.

### Troubleshooting

1. When running `npm install` you may hit permission problems. Ensure that the .npm folder in your user home directory is owned by you, not root.
2. When running `npm install` in a virtual box, you may have issues with symlinks. Run `npm install --no-bin-link` instead.

## Workflow

### Grunt

Grunt is used for running various tasks as part of the front-end development workflow.

The OpenEyes core, and every module, will contain a Gruntfile. The Gruntfile specifies which tasks are required to build the front-end public assets. 

#### Tasks

These are the main core grunt tasks used for developing the front-end:

* lint
* viewdocs:styleguide
* viewdocs:javascript
* compile
* build
* watch
* hub:watch

Certain grunt tasks will need to be run to ensure all public assets have been generated correctly. The default grunt task will run all required tasks for prepping a production ready application.

To run the default grunt task, simply run `grunt` from the root of the OpenEyes application. The default grunt task will also handle running tasks for all enabled modules. 

If you are not sure which grunt task to run, just run the default task!

##### lint task

Uses jshint to check the javascript files for formatting or syntax errors.

##### viewdocs:styleguide task

Generates the CSS stylguide and spins up a connect web-server instance to display the styleguide. (Use the `docs:styleguide` task if you would just like to generate the documentation.) The styleguide documentation parses KSS style comments to generate a living CSS styleguide. See http://warpspire.com/kss/ for more information.

##### viewdocs:javascript task

Generate the JavaScript API docunmentation and spins up a connect web-server instance to display the documentation. This task uses jsdoc3 to parse jsdoc-style comments. (Use the `docs:javascript` task if you would just like to generate the documentation.)

##### watch task

The watch task is used for triggering certain grunt tasks when files change. This is most helpful when working with Sass files, and the watch task will trigger the compass task to auto-compile the Sass when Sass files change.

#### hub:watch task

All `hub:*` related tasks are used for running tasks on the modules, from the core root. The `hub:watch` task will execute the module watch tasks when files in the modules change.

### Summary and suggested workflow

1. Before writing any code, fire up the `grunt watch` and `grunt hub:watch` tasks in different terminal sessions. 
2. Optionally, enable the [livereload chrome extension](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei?hl=en) to automatically reload your page once the Sass has been compiled. 

## Working with Sass, Compass and the foundation framework

Both core and module styles are created in Sass, using the SCSS syntax. We use compass for various useful mixins, and zurb foundation framework for base styles. 

The styles are split into core and module specific. The core styles are included on every page of the application, and the module specific styles are included when viewing the modules. 

All module Sass files need to import the base "openeyes" file, to allow the module sass files to have access to the global variables, functions and mixins. 

The import path for the core sass directory is specified in the `compass` grunt config file for each module.  

**Please note:** As module files depend on the core "openeyes" file, it will not be possible to compile module sass if a module does not exist within the core OpenEyes application.

## Generating the front-end documentation

We use [kss-node](https://github.com/hughsk/kss-node) to generate the styleguide, and [jsdoc3](https://github.com/jsdoc3/jsdoc) to generate the Javascript API documentation. JSDoc requires Java, so ensure it's installed on your system before generating the docs.

* Generate all of the front-end documentation: `grunt docs:all`
* Generate the styleguide: `grunt docs:css`
* Generate the JavaScript API documentation: `grunt docs:javascript`

The generated documentation will be placed within `/docs/public`.
