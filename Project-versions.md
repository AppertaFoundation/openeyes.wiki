OpenEyes Project Versions
=========================

OpenEyes follows the gitflow model for branching and tagging of the repositories. As such, the stable branch of OpenEyes and its modules are all on the master branch.

The versioning number scheme used is essentially _major_ . _minor_ [ . _maintenance_ ]

The use of _minor_ as a description of the second level of release feels somewhat misleading in our situation, as minor releases do tend to carry significant functionality change to them. The numbers are applied as tags to the master branch of the repositories. So (for example) the release for core can be found on the [tags page for OpenEyes](https://github.com/openeyes/OpenEyes/tags).

Modules
-------

Modules follow the same approach as core. The compatibility between modules and core is defined by the _major_ and _minor_ release numbers. So a module with a 1.3 release is compatible with the 1.3 version of the core code. The _maintenance_ number is incremented for core and modules independently. So a module of version 1.3.1 is compatible with the core code of 1.3.6

When a new module is created, the master branch should contain only the README.md document containing a description of intended functionality. Prior to any release, the develop branch can then be used to create the initial code. When the module is ready for release, the standard approach should be followed, with the release number of the module being determined by the target version of the core code.