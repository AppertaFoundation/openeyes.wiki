## Table of Contents
* [Introduction](#wiki-introduction)
* [Preparation](#wiki-preparation)
  * [Enable Gii](#wiki-enable-gii)
  * [Give Gii write permissions](#wiki-give-gii-write-permissions)
* [Design](#wiki-design)
* [Run Gii](#wiki-Run-Gii)
* [Define the event](#wiki-Define-the-event)
  * [From the Specialty drop down choose Ophthalmology](#wiki-from-the-specialty-drop-down-choose-ophthalmology)
  * [Choose Communication event from the Event group drop down](#wiki-choose-communication-event-from-the-event-group-drop-down)
  * [Name the event](#wiki-name-the-event])
  * [Add an element](#wiki-add-an-element)
  * [Add Fields](#wiki-add-Fields)
* [Generate the code](#wiki-generate-the-code)
* [Configure](#wiki-configure)
  * [Add the module to the module array](#wiki-add-the-module-to-the-module-array)
  * [Add tables to the database](#wiki-add-tables-to-the-database)
* [Test](#wiki-test)
* [Removing a module](#wiki-removing-a-module)
  * [Remove the tables from the database](#wiki-remove-the-tables-from-the-database)
  * [Remove the module reference](#wiki-remove-the-module-reference)
  * [Delete files](#wiki-delete-files)
* [References](#wiki-references)

***

## Introduction
This guide gives step by step instructions on how to use the OpenEyes event type generation tool. Events are a core part of OpenEyes, and most new functions will involve the creation of at least one event type.1 Event types are implemented as Yii modules and can be created manually. However the use of the Gii tool<sup>[2](#references)</sup> to create a new module saves a great deal of time and delivers considerably functionality ‘out of the box’. This allows developers to spend more of their time delivering unique code rather than repetitive ‘boilerplate’. Once the code has been auto-generated, the files are then available for customisation as required.

In this guide we will use the tool to create a simple event type for OpenEyes which will allow details of a telephone call from a patient to be recorded in the record. This may well be a real world event type since this sort of communication is often lost, a common cause of patient complaints in many hospitals!
## Preparation
1. ### Enable Gii
   Gii is a module in itself, so an entry in your configuration file needs to be made in order to allow it to run;
   
   > ‣	edit _~/Sites/openeyesdev/openeyes/protected/config/local/common.php_
   
   Edit the configuration file so that gii is included in the array of modules;
   
   ```php
   'modules' => array(
       'gii'=>array(
           'class'=>'system.gii.GiiModule',
           'password'=>'secret'
       ),
   ),
   ```

   If you are running the application within a VirtualBox VM (via Vagrant), you will need to add the default VirtualBox gateway (10.0.2.2) to the `ipFilters` array like so:

   ```php
   'modules' => array(
       'gii'=>array(
           'class'=>'system.gii.GiiModule',
           'password'=>'secret',
           'ipFilters'=>array('10.0.2.2')
       ),
   ),
   ```
   
   Since Gii can modify files, it is important to give access to it via a password, which should be set in the configuration file.
   
2. ### Give Gii write permissions
   Since Gii will be creating files in the modules directory, check that the webserver has write permissions for the modules directory. If it does not, add them with the following commands;
   > ‣	cd ~/Sites/openeyesdev/openeyes/protected 

   > ‣	chmod 775 modules

## Design
Our new event will of a single element called ‘Call Details’ which consists of the following three fields;

| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| Conversation      | Text | A text box allowing entry of notes from the conversation |
| Priority      | Drop down | A drop down indicating the urgency of the call |
| Action      | Boolean | A check box indicating that any action from the call has or has not been taken |

## Run Gii
Gii can be run using the following URL assuming you are running OpenEyes on localhost using the Vagrant setup. If not adjust the URL accordingly.
[http://localhost:8888/gii/default/login](http://localhost:8888/gii/default/login) - if you are not using the Vagrant setup use your specific domain followed by the gii resource "/gii/default/login"

![OpenEyes Gii tool homepage](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyesGiiHomepage.jpg)

Enter the password (defined in the configuration file) and you will be taken to the following screen;

Click on EventTypeModule Generator which will result in the following screen;

![OpenEyes Demo Telecall module generation in Gii](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyesEventModuleTypeCreate.png)

## Define the event

   1. ### From the Specialty drop down choose Ophthalmology
All other medical specialties are available since it is possible that OpenEyes will be used outside of ophthalmology, and the Gii tool will take care of possible future namespace conflicts (e.g. the examination event type will be different between specialties.

   2. ###  Choose Communication event from the Event group drop down
OpenEyes supports the concept of event groups. These are displayed using a different colour for each group so that information on the event groups can be subtly conveyed.

   3. ###  Name the event
Name the event type ‘Telephone Call’.

   4. ### Add an element
No click the add element button and name it ‘Call Details’

   5. ### Add Fields
Using the ‘Add field’ button, add the three fields in the table in the design section above. The screen should now look like this;

![OpenEyes Telecall module fields detail image](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyesEventModuleTypeCreateFields.png)

## Generate the code
Click the ‘Preview button’ and you will be presented with a list of the files that will be generated. Give it a sense check and then press the ‘Generate button’.

## Configure
You now need to configure the system to make use of the new module. Instructions are displayed in the browser after the last step

   1. ### Add the module to the module array
Edit the configuration file to ensure the new module is in the module array;
   ```php
   'modules' => array( 		
      'OphCoTelephonecall', 
      'gii'=>array(
         'class'=>'system.gii.GiiModule',
         'password'=>'secret'
      ),
   ),
   ```

   2. ### Add tables to the database
Use the migration script to add tables to the database;
   > ‣	cd /var/www/protected
   
   > ‣	./yiic migrate --migrationPath=application.modules.OphCoTelephonecall.migrations

## Test
Login to OpenEyes, find a patient and click the add Episode link. 

![OpenEyes TelephoneCall Add Episode](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyes_EventTypeGiiTool_CreateEpisode.jpg)
Clicking ‘Add event’ will show that your new event type is now installed and ready to add;

![OpenEyes TelephoneCall Add Event](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyes_EventTypeGiiTool_CreateEvent.jpg)

Click on TelephoneCall to add the event to the patient, with relevant fields

![OpenEyes TelephoneCall Add Call](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyes_EventTypeGiiTool_CreateTelephoneCall.jpg)

and verify it has been added;

![OpenEyes TelephoneCall Add Call](https://raw.github.com/wiki/openeyes/OpenEyes/OpenEyes_EventTypeGiiTool_CreatedTelephoneCall.jpg)

## Removing a module
In order to remove a module you need to reverse some of the steps described above;

1. ### Remove the tables from the database
   This is done by running the migration again with the addition of the ‘down’ keyword;
   > ‣	./yiic migrate down --migrationPath=application.modules.OphCoTelephonecall.migrations
   
2. ### Remove the module reference
   Edit the configuration file to remove the reference to the module which was added previously
   
3. ### Delete files
   Delete the module and all its files;
   > ‣	cd /var/www/protected/modules

   > ‣	rm -r OphCoTelephonecall
 
## References
1.	[OpenEyes Clinical Events Types Modules Development](https://github.com/openeyes/OpenEyes/wiki/Event-Type-Module-Development-Guide)
2.	[Automatic Code Generation using Gii](http://www.yiiframework.com/doc/guide/1.1/en/topics.gii)