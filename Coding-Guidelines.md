OpenEyes coding guidelines
==========================

We recommend that third party developers follow the same house style used by the core team for coding, to ensure consistency.  These are some very basic guidelines that we will add to as required.

Note that these are *guidelines* not *rules*.  In some cases we are not currently in line with these in the core code, but we're heading towards these ourselves.  In addition to encouraging consistency, the guidelines are likely to form part of our process when reviewing third party code for inclusion in the core via a pull request.

PHP
---

* Code MUST use tabs for indenting, not spaces.
* Excepting our indenting, we try to follow the PHP Framework Interoperability Group [PSR2 Coding Style Guide](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md).
* Variable names MUST be lower_underscore format
* Model relation names MUST be camelCase format
* When in doubt, do things the [Yii](http://www.yiiframework.com) way.
* Code should be documented using [PHPDoc](http://www.phpdoc.org/).  
* Where possible in the development of event type modules, call methods on inherited core code rather than reinventing things.  We will continue to improve these available methods.

HTML
----

* As far as possible we are aiming at HTML5 compliance.  
* The Moorfields implementation is currently targetted at and tested against webkit (Recent versions of Chrome and Safari) as this is what we are deployed to because of our need for a strong HTML5 implementation for EyeDraw.

JavaScript
----------

* Avoid relying on DOM selectors which may be fragile (e.g. an element's relative position). Ideally there should be a distinction between CSS classes which are used for control (javascript) and styling. 

See also
--------

* [Event type module development guide](Event-Type-Module-Development-Guide)
* [Module API Guide](Module-API)
* [File (asset) management](File-Management)
* [Disorders](Disorders)