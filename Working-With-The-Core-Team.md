Working with the core team
==========================

General
-------

We have a number of third parties working independently on _event types as modules_.  

We recommend that such developers review the [Coding Guidelines](Coding-Guidelines) and [Event type module development guide](Event-Type-Module-Development-Guide).

Developers can request to join our discussion list for third party developers by sending a blank email to: dev+subscribe@openeyes.org.uk

If you need to share repositories with members of the core development team, you can find them listed as organizational members at: https://github.com/openeyes

The latest stable release can be found in the master branch of the repository.

Setup and installation documentation is available from the documentation section of the website

We are beginning to evolve some documentation for developers on our github wiki including coding guidelines and our Event type module development guide. This will be an ongoing effort/struggle.

Issues in the core should be logged through the github issues system. This may change in the future, but any such change will make sure outstanding issues are migrated across.

Git conventions
---------------

Our git workflow is based on [gitflow](http://nvie.com/posts/a-successful-git-branching-model/), with the following notes/amendments:

* Releases are tagged from the master branch in the format x.y.z
* New module repositories should be initialised with just a README.md file in the master branch, and all ongoing development should take place in the develop branch until the module is ready for release.
* Feature branches are in the format feature/name_of_feature
* Release branches are in the format release/x.y
* Merges should not be fast forward (use the --no-ff flag)
* Rebasing is permitted on feature branches, but never on master or develop

Forking and pull requests
-------------------------

Generally speaking, we would ask that major changes to the core are not undertaken without discussion with the core team. The reason for this is that the changes may be a part of our future plans, and we would want to combine our efforts rather than compete. That being said we will happily review and bug-fix pull requests on master. Functional changes are preferred on the develop branch. 

For the development of third party modules we'd recommend creating your own repository and either making this public, and letting us know where it is, or else keeping it private and sharing it with the core team members if and when required.  For clarity we'd recommend naming your local repository following the convention for naming _event types as modules_ discussed on our [Event type module development guide](Event-Type-Module-Development-Guide).  EG: OphTrOperationnote

For developers who want to feed their work into the core distribution of OpenEyes for the benefit of others, please contact us about this.  We will probably recommend that we create a core repository matching the name of your module then invite you to submit a pull request against it from your local repository.  

Misc
----

When coding, the core development team ask that you wear at least one hat of your choosing.