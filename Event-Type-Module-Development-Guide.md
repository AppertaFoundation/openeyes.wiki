**This page needs to be reviewed as some details do not reflect more recent changes to the codebase (1.5 onwards) **

OpenEyes Module Development Guide
=================================

Introduction to event types as modules
--------------------------------------

OpenEyes consists of the core Yii framework, the core OpenEyes code, and a set of optional modules.  The core development team at Moorfields is focused on creating and improving the core code to better facilitate third party developers being able to write useful modules which can be plugged in.  They are also developing modules themselves based on this core.  Third parties are free to develop any modules they wish for their own local use, and optionally to contribute them for distribution as part of the main OpenEyes distribution.  In some cases a module might cover something site specific like functionality to handle integration with a heavily custom local PAS - we attempt to keep anything site specific out of the core codebase.  In other cases it might add generic functionality such as the [EyeDraw](https://github.com/openeyes/EyeDraw) widget which adds the ability to include technical drawings of eyes as an HTML5 tool.  But the majority of modules are anticipated to be _event types as modules_.  

The architecture of OpenEyes is built around the concepts of an _episode_ - a contiguous period of patient care related to a particular medical subspecialty, and these episodes are composed of discrete _events_.  An event might be a letter being sent to the patient, an appointment being booked, an examination being carried out, an operation being scheduled, a prescription being made, etc.  There are many _types_ of event which may occur within an episode.  Present examples include: Booking, Prescription, Correspondence, and Operation note.  The majority of ongoing OpenEyes development is likely to lie in the addition of new _event types_, each of which can be created as a discrete module which can plug into the core code and the features of other modules by internal API calls.  

Given the importance of this concept of _event types as modules_ - and this being where the bulk of development is likely to happen, this document is intended to be an introduction to developing an event type as module.

Module development tutorial
---------------------------

This document assumes that you already have a working OpenEyes installation up and running.  If you haven’t installed OpenEyes yet you should refer to the [installation guide](https://github.com/openeyes/OpenEyes/wiki/OpenEyes-Installation).

This tutorial walks you through creating a simple OpenEyes event type module.  The event type we’ll be creating is “Operation anaesthetic” and will hold various pieces of information related to how the anaesthesia for an operation was performed.

This process should only be followed on a development instance that doesn’t contain live patient data.

The naming convention for event type modules is: {specialty code}{group code}{name}

This is evident in the name of the Operation note module - OphTrOperationnote.  Oph is the short code for Opthalmology.  Other short codes for specialties can be found in the specialty table of the database.

The next two letters refer to the _event group_.  To make the interface more intuitive each event type has a group associated with it.  A list of these groups can be found in the event_group table.  In this case 'Tr' is used as the short code for the group 'Treatment'.  Finally we have the name we want to give the module itself: 'operation note' becomes 'Operationnote'.  

The long name for our new module is “Telephone Call” so the module name will be OphCoTelephonecall.  Note the camel-casing, the long name is only camel-cased at the beginning and not for the second word ‘call’.  This is to make it programmatically easy to break the module name apart into it’s three separate components, so it’s important that all external developers keep to this convention.

### Step 1

Make sure that you’ve correctly configured your git user.name and user.email values.  If you’ve already done this you can skip this step.

```bash
$ git config --global user.name 'Fred Devellopar'
$ git config --global user.email 'fred@openeyes.org.uk' 
```

If you plan to store the code on Github you’ll also need to make sure you have your ssh key configured in your Github account.

### Step 2

Create a placeholder README.md file for your module containing the following text:

```
This module is currently under development and has no stable releases
```

### Step 3

Initialise the directory as a git repository and create a develop branch

```bash
$ git init
$ git add README.md
$ git commit -m 'Initial commit'
$ git checkout -b develop
```

### Step 4

Use the [Event Type Generation Tool](https://github.com/openeyes/OpenEyes/wiki/Event-Type-Generation-Tool) to generate your module. This tool provides all you need to start a new module. The rest of the guide just describes some of the internals of modules as how to post it to git.

### Step 5

Optional: if you want to store the code for this module on Github, log into your Github account and create a new repository for the module.  After creating the repository you will be given a page with some next steps issue the last two commands listed in the Github ‘Next steps’ section, which should be similar to:

```bash
$ git remote add origin git@github.com:githubusername/OphTrModulename.git
$ git push -u origin develop
```

The module has now been created as a github repo.  Alternatively if you don’t want to use Github you can simply move the directory to your own git server.


If you’re not using Github and have your own git server then you’ll need to clone the repo from there.

### Step 6

As described in the guide the module contains a migration file in modules/OphTrModulename/migrations/. Yii Migrations contain up() and down() methods with the code snippet below.  Below is a generic explanation of what these methods do. 

```php
public function up() {

// Get the event group for ‘Communication events’

        $group = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_group')
            ->where('name=:name',array(':name'=>'Communication events'))
            ->queryRow();

// Create the new Telephone Call event_type

        $this->insert('event_type', array(
            'name' => 'Telephone Call',
            'event_group_id' => $group['id'],
            'class_name' => 'OphCoTelephonecall'
        ));

// Get the newly created event type

        $event_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_type')
            ->where('name=:name', array(':name'=>'Telephone Call'))
            ->queryRow();

// Create an element for the new event type called CallDetails
        
        $this->insert('element_type', array(
            'name' => 'Call Details',
            'class_name' => 'CallDetails',
            'event_type_id' => $event_type['id'],
            'display_order' => 1,
            'default' => 1,
        ));

// Create a table to store the CallDetails element

        $this->createTable('et_call_details', array(
            ....
    }

public function down() {
// Drop the table created for CallDetails

        $this->dropTable('et_call_details');


// Find the event type

        $event_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_type')
            ->where('name=:name', array(':name'=>'Telephone Call'))
            ->queryRow();

// Find the CallDetails element type

        $element_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('element_type')
            ->where('name=:name and event_type_id=:event_type_id',array(
                ':name'=>'Details',
                ':event_type_id'=>$event_type['id']
            ))->queryRow();

// Delete the CallDetails element type

        $this->delete('element_type','id='.$element_type['id']);

// Delete the event type

        $this->delete('event_type','id='.$event_type['id']);

    }
```

The up() method does the following:

* Looks up the id of the “Communication events” group in the event_group table
* Creates the new event type in the Communication events group
* Looks up the newly created event_type
* Creates the new default element_type for the Call Details element
* Creates a sql table to store data for the call details element

The down() method effectively reverts all of the changes made by the up() method.  The steps for this are:

* Drops the details element table
* Finds the new event_type
* Finds the new element_type
* Deletes the new element_type
* Deletes the new event_type

Some notes relevant to the writing of migrations:

All tables created for a module should be lowercase and prefixed with:

```
{event group shortcode}_{specialty code}{module name}_
```

All element_types must have a corresponding sql table

All element_type sql tables must include the event_id field with a foreign key constraint pointing to the event table.

All sql tables created by any OpenEyes module must include the created_user_id, last_modified_user_id, created_date and last_modified_date fields with the two constraints detailed above for the user id fields.  These are used for auditing purposes and creating any table without these fields will cause OpenEyes to throw an exception if save() is called on the table’s model.


### Module-specific styling and Javascript

Adding your own custom CSS and javascript for your module is very straightforward.

Any javascript files placed in the js/ directory of your module will automatically be loaded for any controller actions executed within your module.

Similarly, any css placed in the css/ directory of your module will automatically be loaded whenever any views in your module are loaded.

### General notes on the OpenEyes module architecture

The controller for your module inherits from BaseEventTypeController which conveniently gives you create, update and view methods which work automatically out of the box with the fields you’ve defined for your element_types.  This means creating simple form-based modules is very quick and easy and the views for which can be just a handful of lines.  The core team is very keen to keep this workflow simple so if there is anything we can add to it to make module development quicker and easier please let us know.

Browsing the core controller BaseEventTypeController.php will give you some insight into how the module architecture works.  You can override any of the methods in this controller in your module controller if you need to do something special, but we would prefer that you contact the core team beforehand to see if there is a way we can implement what you need generically so that it benefits all users of OpenEyes rather than just being specific to one module.

Browsing the BaseEventTypeController, you will notice there are the concepts of ‘default’, ‘non-default’ and ‘optional’ element types.  Default element types are always loaded into the form when you create a new event, non-default and optional element types are not included by default.  Non-default element types are currently in use in the Operation node module, where we have the concept of procedure-specific element types.  Each procedure has a corresponding element type which is loaded into the form when the procedure is selected.  This functionality is entirely module-specific, but serves as a useful example if you want to achieve something similar in one of your own modules.  Upcoming modules to be built by the core team will include an example of optional element types, allowing users to add new elements to the form simply by clicking on placeholders at the bottom of the page.