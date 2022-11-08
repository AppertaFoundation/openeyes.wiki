
> **NOTE:** Much of this wiki is currently out of date and should not be relied upon.
> If you would like to volunteer to update the Wiki, please contact openeyes@apperta.org

OpenEyes wiki
=============

Welcome to the OpenEyes wiki. Some information is currently out of date, but is still a good starting point

* [Quick Start](wiki/Quick-Start) - a quick start guide to development
* [Coding Guidelines](wiki/Coding-Guidelines)
* [Project Versions](wiki/Project-Versions)
* [Working with the core team](wiki/Working-With-The-Core-Team)
* [Installing OpenEyes on Windows 7 SP1](wiki/Installing-OpenEyes-on-Windows-7-SP1)


Project Overview
================

The github repository contains core code, and modules which extend the functionality of this core. Each repository follows the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) methodology for branching. Thus the stable branch for any repository is on the master branch. Latest changes can be found on the develop branch.

Special modules worthy of note are:
* [Sample](https://github.com/appertafoundation/Sample) - contains sample data
* [Eyedraw](https://github.com/appertafoundation/eyedraw) - drawing tool used in several modules for capturing eye analysis.

Not all modules are in a usable state. Modules that are currently production ready are:
* OphCiExamination
* OphCiPhasing
* OphCoCorrespondence
* OphCoTherapyapplication
* OphDrPrescription
* OphLeIntravitrealinjection
* OphOuAnaestheticsatisfactionaudit
* OphTrConsent
* OphTrIntravitrealinjection
* OphTrLaser
* OphTrOperationbooking
* OphTrOperationnote
* OphCoDocument
* OphInBiometry

All other modules are likely to be experimental and/or functionally incomplete. Their use is not supported by the dev team of OpenEyes.