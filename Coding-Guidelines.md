OpenEyes coding guidelines
==========================

We recommend that third party developers follow the same house style used by the core team for coding, to ensure consistency.  These are some very basic guidelines that we will add to as required.

In some cases we are not currently in line with these in the core code, but we're heading towards these ourselves.  In addition to encouraging consistency, the guidelines are likely to form part of our process when reviewing third party code for inclusion in the core via a pull request.

PHP
---

* Code should adhere to the MUST clauses of the [PSR-2](http://www.php-fig.org/psr/psr-2/) guidelines.
* Code should be documented using [PHPDoc](http://www.phpdoc.org/).  
* Where possible in the development of event type modules, call methods on inherited core code rather than reinventing things.  We will continue to improve these available methods.

The main modules and core code have been checked by PHP CS code fixer to make sure everything is [PSR-2](http://www.php-fig.org/psr/psr-2/) compliant however there are still many inconsistencies in the code in regard to style, particularly with the naming of variables and tab indentation in views. All new code should follow the guidelines, old code should be updated when convenient.

**If you do re-format code, please ensure the change is committed separately from any functional change.**

_**Note** In the past, the standard has been to indent code with tabs, but this inconsistency with the PSR-2 standards makes little sense. As such, all new code should be indented with spaces as per PSR-2. Where old code has not been corrected yet, please follow the old indentation approach._

HTML
----

* As far as possible we are aiming at HTML5 compliance.  
* The Moorfields implementation is currently targeted at and tested against webkit (Recent versions of Chrome and Safari) as this is what we are deployed to because of our need for a strong HTML5 implementation for EyeDraw.

JavaScript
----------

* Avoid relying on DOM selectors which may be fragile (e.g. an element's relative position). 
* There should be a distinction between CSS classes which are used for control (javascript) and styling. 

See also
--------

* [Event type module development guide](Event-Type-Module-Development-Guide)
* [Module API Guide](Module-API)
* [File (asset) management](File-Management)
* [Disorders](Disorders)