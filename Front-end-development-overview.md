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

(If using Vagrant, all of these dependencies will be installed for you within your virtual machine.)

## Adding compiled files to the repository

We add all compiled files and client-side packages to the repository. This might change in the future, but we do this to allow us to deploy the production application without having to compile.

### Troubleshooting

1. When running `npm install` you may hit permission problems. Ensure that the .npm folder in your user home directory is owned by you, not root.
2. When running `npm install` in a virtual box, you may have issues with symlinks. Run `npm install --no-bin-link` instead.

## Grunt

Grunt is used for running various tasks as part of the front-end development workflow.

The OpenEyes core, and every module, will contain a Gruntfile. The Gruntfile specifies which tasks are required to build the front-end public assets. 

### Core grunt tasks

* lint
* docs:css
* docs:javascript
* compile
* build
* watch
* hub:watch

##### lint task

Uses jshint to check the javascript files for formatting or syntax errors.

##### docs:css task

Generates the CSS stylguide. 

##### docs:javascript task

Generate the JavaScript API documentation. 

##### docs:all task

Generate both the styleguide and javascript documentation.

##### watch task

The watch task is used for triggering certain grunt tasks when files change. This is most helpful when working with Sass files, and the watch task will trigger the compass task to auto-compile the Sass when Sass files change.

#### hub:watch task

All `hub:*` related tasks are used for running tasks on the modules, from the core root. The `hub:watch` task will execute the module watch tasks when files in the modules change.

## Working with Sass, Compass and the foundation framework

Both core and module styles are created in Sass, using the SCSS syntax. We use compass for various useful mixins, and zurb foundation framework for base styles. 

The styles are split into core and module specific. The core styles are included on every page of the application, and the module specific styles are included when viewing the modules. 

## Generating the front-end documentation

### Prep

Ensure you have JAVA all other project dependencies installed.

Ensure you have the following modules installed:

* eyedraw
* OphCiExamination
* OphCiPhasing
* OphCoCorrespondence
* OphCoTherapyapplication
* OphDrPrescription
* OphLeEpatientletter
* OphLeIntravitrealinjection
* OphOuAnaestheticsatisfactionaudit
* OphTrConsent
* OphTrIntravitrealinjection
* OphTrLaser
* OphTrOperationbooking
* OphTrOperationnote

### Running the generation commands

We use grunt to generate our front-end docs:

* `grunt docs:all` - Generate all of the front-end documentation: 
* `grunt docs:css` - Generate the styleguide: 
* `grunt docs:javascript` - Generate the JavaScript API documentation: 

The generated documentation will be placed within `/docs/public/index.php`.
