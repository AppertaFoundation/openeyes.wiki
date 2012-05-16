Working with the core team
==========================

General
-------

We have a number of third parties working independently on _event types as modules_.  

We recommend that such developers review the [Coding Guidelines](wiki/Coding-Guidelines) and [Event type module development guide](wiki/Event-Type-Module-Development-Guide).

Developers can request to join our discussion list for third party developers by sending a blank email to: dev+subscribe@openeyes.org.uk

If you need to share repositories with members of the core development team, you can find them listed as organizational members at: https://github.com/openeyes

We will be moving shortly to the 'development' branch becoming a stable basis for development to pivot around and will make clear when our recommendation changes to this branch. Meanwhile we currently recommend that developers checkout the release/0.10.0-moorfields branch if they plan to work on the code.

Setup and installation documentation is available from the documentation section of the website

We are beginning to evolve some documentation for developers on our github wiki including coding guidelines and our Event type module development guide.

Issues in the core should be logged through the github issues system for the moment. Though we will be making our internal JIRA system available in due course, and will transition logged issues across to this so that we can keep everything in one place Links for this will follow when this becomes available.

Forking and pull requests
-------------------------

We would suggest that third parties take a fork of the release/0.10.0-moorfields branch into a repository under their own control.  Though as far as possible we would encourage people not to make heavy modifications to the core, we are happy to accept pull requests on this branch for any patches or tweaks to the core code.

For the development of third party modules we'd recommend creating your own repository and either making this public, and letting us know where it is, or else keeping it private and sharing it with the core team members if and when required.  For clarity we'd recommend naming your local repository following the convention for naming _event types as modules_ discussed on our [Event type module development guide](wiki/Event-Type-Module-Development-Guide).  EG: OphTrOperationnote

For developers who want to feed their work into the core distribution of OpenEyes for the benefit of others, please contact us about this.  We will probably recommend that we create a core repository matching the name of your module then invite you to submit a pull request against it from your local repository.  

We will be instituting a review process for absorbing any third party code into the core, to ensure consistency and security, but we hope we can make that light and straightforward for all concerned.

The core development team are moderately fond of alcohol.  Also: kittens.
