OpenEyes coding guidelines
==========================

We recommend that third party developers follow the same house style used by the core team for coding, to ensure consistency.  These are some very basic guidelines that we will add to as required.

Note that these are *guidelines* not *rules*.  In some cases we are not currently in line with these in the core code, but we're heading towards these ourselves.  In addition to encouraging consistency, the guidelines are likely to form part of our process when reviewing third party code for inclusion in the core via a pull request.

PHP
---

* Tabs not spaces
* Opening braces on the same line as the statement (1TBS), with the exception of class definitions where they're on a newline (K&R).  (This is not yet entirely consistent in core)  EG:

```php
    <?php
    class BaseEventTypeElement extends BaseElement
    {
        function getElementType() {
            return ElementType::model()->find('class_name=?', array(get_class($this)));
        }
    }
```

* Where possible in the development of event type modules, call methods on inherited core code rather than reinventing things.  We will continue to improve these available methods.
* When in doubt, do things the [Yii](http://www.yiiframework.com "Yii Framework website")  way.
* When still in doubt, follow the [Pear coding standards](http://pear.php.net/manual/en/standards.php "Pear coding standards on php.net"), except that it will use tabs rather than spaces.
* Use of [PHPDoc](http://www.phpdoc.org/) throughout.  

HTML
----

* As far as possible we are aiming at HTML5 compliance.  
* The Moorfields implementation is currently targetted at and tested against webkit (Recent versions of Chrome and Safari) as this is what we are deployed to because of our need for a strong HTML5 implementation for EyeDraw.

JavaScript
----------

* Avoid relying on DOM selectors which may be fragile (e.g. an element's relative position). Ideally there should be a distinction between CSS classes which are used for control (javascript) and styling. 

See also
--------

* [Event type module development guide](wiki/Event-Type-Module-Development-Guide)
