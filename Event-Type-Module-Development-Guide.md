OpenEyes Module Development Guide
=================================

Introduction to event types as modules
--------------------------------------

OpenEyes consists of the core Yii framework, the core OpenEyes code, and a set of optional modules.  The core development team at Moorfields is focused on creating and improving the core code to better facilitate third party developers being able to write useful modules which can be plugged in.  They are also developing modules themselves based on this core.  Third parties are free to develop any modules they wish for their own local use, and optionally to contribute them for distribution as part of the main OpenEyes distribution.  In some cases a module might cover something site specific like functionality to handle integration with a heavily custom local PAS - we attempt to keep anything site specific out of the core codebase.  In other cases it might add generic functionality such as the [EyeDraw](https://github.com/openeyes/EyeDraw) widget which adds the ability to include technical drawings of eyes as an HTML5 tool.  But the majority of modules are anticipated to be _event types as modules_.  

The architecture of OpenEyes is built around the concepts of an _episode_ - a contiguous period of patient care related to a particular medical subspecialty, and these episodes are composed of discrete _events_.  An event might be a letter being sent to the patient, an appointment being booked, an examination being carried out, an operation being scheduled, a prescription being made, etc.  There are many _types_ of event which may occur within an episode.  Present examples include: Booking, Prescription, Correspondence, and Operation note.  The majority of ongoing OpenEyes development is likely to lie in the addition of new _event types_, each of which can be created as a discrete module which can plug into the core code and the features of other modules by internal API calls.  

Given the importance of this concept of _event types as modules_ - and this being where the bulk of development is likely to happen, this document is intended to be an introduction to developing an event type as module.

Module development tutorial
---------------------------

This document assumes that you already have a working OpenEyes installation up and running.  If you haven’t installed OpenEyes yet you should refer to the installation guides on the [website documentation page](http://www.openeyes.org.uk/documentation.html).

Booking and operation event types are still contained in the core codebase for legacy reasons.  Over time we will refactor these in line with the _event types as modules_ concept which is in use for Prescription, Correspondence, and Operation Note.

This tutorial walks you through creating a simple OpenEyes event type module.  The event type we’ll be creating is “Operation anaesthetic” and will hold various pieces of information related to how the anaesthesia for an operation was performed.

This process should only be followed on a development instance that doesn’t contain live patient data.

The naming convention for event type modules is: {specialty code}{group code}{name}

This is evident in the name of the Operation note module - OphTrOperationnote.  Oph is the short code for Opthalmology.  Other short codes for specialties can be found in the specialty table of the database.

The next two letters refer to the _event group_.  To make the interface more intuitive each event type has a group associated with it.  A list of these groups can be found in the event_group table.  In this case 'Tr' is used as the short code for the group 'Treatment'.  Finally we have the name we want to give the module itself: 'operation note' becomes 'Operationnote'.  

The long name for our new module is “Operation anaesthetic” so the module name will be OphTrOperationanaesthetic.  Note the camel-casing, the long name is only camel-cased at the beginning and not for the second word ‘anaesthetic’.  This is to make it programmatically easy to break the module name apart into it’s three separate components, so it’s important that all external developers keep to this convention.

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

Copy the module skeleton to a new module directory in your home directory.

```bash
$ cp -R /var/www/openeyes/protected/skeleton/module ~/OphTrOperationanaesthetic 
```

### Step 5

In the OphTrOperationanaesthetic directory rename the ExampleModule.php file to reflect the new module name.

```bash
$ cd OphTrOperationanaesthetic
$ mv ExampleModule.php OphTrOperationanaestheticModule.php
```

### Step 6

In the file OphTrOperationanaestheticModule.php we want to change all instances of the word ‘Example’ to ‘OphTrOperationanaesthetic’

```bash
$ sed -i 's/Example/OphTrOperationanaesthetic/g' OphTrOperationanaestheticModule.php
```

Note, if you’re using a mac, the sed command here won’t work, you’ll need to use:   sed -i 's/Example/OphTrOperationanaesthetic/g'

### Step 7

Optional: if you want to store the code for this module on Github, log into your Github account and create a new repository for the module.  After creating the repository you will be given a page with some next steps issue the last two commands listed in the Github ‘Next steps’ section, which should be similar to:

```bash
$ git remote add origin git@github.com:githubusername/OphTrOperationanaestheticModule.git
$ git push -u origin develop
```

The module has now been created as a github repo with the module skeleton.  Alternatively if you don’t want to use Github you can simply move the directory to your own git server.

### Step 8

Next we want to clone the new repo into the modules directory of your OpenEyes instance.  If you pushed the repo up to Github, the commands for this will be along the lines of:

```bash
$ cd /var/www/openeyes/protected/modules
$ git clone git@github.com:m4rkw/OphTrOperationanaestheticModule.git OphTrOperationanaesthetic
$ git checkout develop
```

If you’re not using Github and have your own git server then you’ll need to clone the repo from there.

### Step 9

Edit the config/local/common.php file and add your new module into the modules list, eg:

```php
        'modules' => array(
                'OphTrOperationnote',
                'OphTrOperationanaesthetic',
        ),
```

If you don’t have the modules section in your config/local/common.php, refer to step 6 of the development upgrade steps at the beginning of this document.

### Step 10

The next step is to create a migration for the module which will add the module’s event_type to the event_type table and define one or more elements for the module.  We start by creating the migration:

```bash
$ cd /var/www/openeyes/protected
$ mkdir modules/OphTrOperationanaesthetic/migrations
$ ./yiic migrate --migrationPath=application.modules.OphTrOperationanaesthetic.migrations create initial_migration_for_ophtroperationanaesthetic
```

(Type yes at the prompt to confirm you want to create the migration)

### Step 11

This will create a new migration file in modules/OphTrOperationanaesthetic/migrations/.  Edit this file with your favourite text editor and define the up() and down() methods with the code snippet below.  A full explanation of what these methods do is below.

```php
public function up() {

// Get the event group for ‘Treatment events’

        $group = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_group')
            ->where('name=:name',array(':name'=>'Treatment events'))
            ->queryRow();

// Create the new Operation anaesthetic event_type

        $this->insert('event_type', array(
            'name' => 'Operation anaesthetic',
            'event_group_id' => $group['id'],
            'class_name' => 'OphTrOperationanaesthetic'
        ));

// Get the newly created event type

        $event_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_type')
            ->where('name=:name', array(':name'=>'Operation anaesthetic'))
            ->queryRow();

// Create an element for the new event type called ElementDetails
        
        $this->insert('element_type', array(
            'name' => 'Details',
            'class_name' => 'ElementDetails',
            'event_type_id' => $event_type['id'],
            'display_order' => 1,
            'default' => 1,
        ));

// Create a table to store the ElementDetails element

        $this->createTable('et_ophtroperationanaesthetic_details', array(
            'id' => 'int(10) unsigned NOT NULL AUTO_INCREMENT',
            'event_id' => 'int(10) unsigned NOT NULL',
            'anaesthetist_id' => 'int(10) unsigned',
            'comments' => 'varchar(255)',
            'last_modified_user_id' => 'int(10) unsigned NOT NULL DEFAULT 1',
            'last_modified_date' => 'datetime NOT NULL DEFAULT \'1901-01-01 00:00:00\'',
            'created_user_id' => 'int(10) unsigned NOT NULL DEFAULT 1',
            'created_date' => 'datetime NOT NULL DEFAULT \'1901-01-01 00:00:00\'',
            'PRIMARY KEY (`id`)',
            'KEY `et_ophtroperationanaesthetic_details_event_id_fk` (`event_id`)',
            'KEY `et_ophtroperationanaesthetic_details_anaesthetist_id_fk` (`anaesthetist_id`)',
            'KEY `et_ophtroperationanaesthetic_details_created_user_id_fk` (`created_user_id`)',
            'KEY `et_ophtroperationanaesthetic_details_last_modified_user_id_fk` (`last_modified_user_id`)',
            'CONSTRAINT `et_ophtroperationanaesthetic_details_event_id_fk` FOREIGN KEY (`event_id`) REFERENCES `event` (`id`)',
            'CONSTRAINT `et_ophtroperationanaesthetic_details_anaesthetist_id_fk` FOREIGN KEY (`anaesthetist_id`) REFERENCES `consultant` (`id`)',
            'CONSTRAINT `et_ophtroperationanaesthetic_details_created_user_id_fk` FOREIGN KEY (`created_user_id`) REFERENCES `user` (`id`)',
            'CONSTRAINT `et_ophtroperationanaesthetic_details_last_modified_user_id_fk` FOREIGN KEY (`last_modified_user_id`) REFERENCES `user` (`id`)',
        ), 'ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_bin');

    }

public function down() {
// Drop the table created for ElementDetails

        $this->dropTable('et_ophtroperationanaesthetic_details');


// Find the event type

        $event_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('event_type')
            ->where('name=:name', array(':name'=>'Operation anaesthetic'))
            ->queryRow();

// Find the ElementDetails element type

        $element_type = $this->dbConnection->createCommand()
            ->select('id')
            ->from('element_type')
            ->where('name=:name and event_type_id=:event_type_id',array(
                ':name'=>'Details',
                ':event_type_id'=>$event_type['id']
            ))->queryRow();

// Delete the ElementDetails element type

        $this->delete('element_type','id='.$element_type['id']);

// Delete the event type

        $this->delete('event_type','id='.$event_type['id']);

    }
```

The up() method does the following:

* Looks up the id of the “Treatment events” group in the event_group table
* Creates the new event type in the Treatment events group
* Looks up the newly created event_type
* Creates the new default element_type for the Details element
* Creates a sql table to store data for the details element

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

### Step 12

You should now be able to apply the migration to create the new event type, element type and the table for the details element.

```bash
$ cd /var/www/openeyes/protected
$ ./yiic migrate --migrationPath=application.modules.OphTrOperationanaesthetic.migrations
```

### Step 13

After creating a new migration it’s a good idea to test the down() method after applying it, and then migration back up again.  The following commands will revert the new migration and then re-apply it again.  If your down() method is correct this should work smoothly without errors.
 
```bash
$ ./yiic migrate --migrationPath=application.modules.OphTrOperationanaesthetic.migrations down 1
$ ./yiic migrate --migrationPath=application.modules.OphTrOperationanaesthetic.migrations
```

### Step 14

Now we need to create a model for the sql table created for the new element type.

```bash
$ cd /var/www/openeyes/protected/modules/OphTrOperationanaesthetic/models
$ git mv ElementExample.php ElementDetails.php
```

### Step 15

Edit the ElementDetails.php file and change the class name near the top from ElementExample to ElementDetails.

### Step 16

In the same file find the tableName() method and change the sql table from ‘example_element’ to ‘et_ophtroperationanaesthetic_details’

### Step 17

In the rules() method, add the fields anaesthetist_id and comments to the ‘safe’ array, create a ‘required’ rule for both anaesthetist_id and comments, and add both fields to the safe search list.  When done your rules method should look like this:

```php
public function rules()
{
  return array(
    array('event_id, anaesthetist_id, comments', 'safe'),
    array('anaesthetist_id, comments', 'required'),
    // The following rule is used by search().
    // Please remove those attributes that should not be searched.
    array('id, event_id, anaesthetist_id, comments', 'safe', 'on' => 'search'),
  );
}
```

### Step 18

Add a new relation to the relations() method array to define how to look up the anaesthetist.

```php
'anaesthetist' => array(self::BELONGS_TO, 'User', 'anaesthetist_id'),
```

### Step 19

Add some attribute labels to the attributeLabels() method array to set what the field labels should be on the forms.

```php
public function attributeLabels()
{
  return array(
    'anaesthetist_id' => 'Anaesthetist',
    'comments' => 'Comments',
  );
}
```

### Step 20

Now we need to create some views for the Details element.  We need three views - create, update and view.  Create these as indicated below:

protected/modules/OphTrOperationanaesthetic/views/default/create_ElementDetails.php

```php
<div class="<?php echo $element->elementType->class_name?>">
        <h4 class="elementTypeName"><?php echo $element->elementType->name ?></h4>

        <?php echo $form->dropDownList($element, 'anaesthetist_id', CHtml::listData($element->anaesthetist_list, 'id', 'FullName'),array('empty' => '- Please select -'));?>
        <?php echo $form->textArea($element, 'comments', array('rows' => 4, 'cols' => 60))?>
</div>
```

protected/modules/OphTrOperationanaesthetic/views/default/update_ElementDetails.php

```php
<div class="<?php echo $element->elementType->class_name?>">
        <h4 class="elementTypeName"><?php echo $element->elementType->name ?></h4>

        <?php echo $form->dropDownList($element, 'anaesthetist_id', CHtml::listData($element->anaesthetist_list, 'id', 'FullName'),array('empty' => '- Please select -'));?>
        <?php echo $form->textArea($element, 'comments', array('rows' => 4, 'cols' => 60))?>
</div>
```

protected/modules/OphTrOperationanaesthetic/views/default/view_ElementDetails.php

```php
<h4><?php echo $element->elementType->name ?></h4>

<div class="eventHighlight">
        <h4><?php echo CHtml::encode($element->getAttributeLabel('anaesthetist_id'))?>: <?php echo $element->anaesthetist->fullName?></h4>
        <h4><?php echo CHtml::encode($element->getAttributeLabel('comments'))?>: <?php echo $element->comments?></h4>
</div>
```

Note that the create and update views are identical - this is often the case however they are kept as separate files because occasionally it’s necessary to have slightly different code in the update view.

### Step 21

There’s just one thing left to do, you may have noticed in the create and update views that we’re referencing a property of the details element that doesn’t actually exist - $element->anaesthetist_list.  This will be the list of anaesthetist options that will populate the dropdown list.  We need to create this as a getter method in the ElementDetails model:

```php
public function getAnaesthetist_list() {
  $criteria = new CDbCriteria;
  $criteria->compare('is_doctor',1);
  $criteria->order = 'first_name,last_name asc';

  return User::model()->findAll($criteria);
}
```

### Step 22

That’s it, our new module should now be working.  If you browse to a patient record and then go to ‘episodes and events’ you should now be able to add a new event of the type “Operation anaesthetic” and be able to select an anaesthetist, put some comments in and have it saved back to the database.  Editing and viewing of the new event should also work.

You’ll also find that if you leave either of the fields blank you won’t be able to save the event, as we defined both fields as ‘required’ in the ElementDetails model.  Additional validation rules can be defined to your needs, these are detailed in the Yii framework documentation.

### Form input types

This tutorial only used two different types of HTML input field, but several are supported in the module API.  These form input methods allow external developers to very quickly create simple clean forms with several fields in a consistent style without having to think much about the HTML markup.

All of these input types are called as object methods of the $form object which is available in every element view.  This is a list of the currently supported input field types.  Some of these are direct abstractions of methods in the Yii framework, others have been extended with additional parameters.

```php
$form->dropDownList($model, $field, $data, $htmlOptions)
```

Renders a dropdown list as a html \<select\> input.

```
$model: the element model (available as $element in all of the element views)
$field: the field of the model that the input is for
$data: a list of possible options for the dropdown as an associative array, eg id => value
$htmlOptions: additional html parameters (see CHtml::dropDownList in the Yii documentation for more information)

$form->dropDownListRow($model, $fields, $datas, $htmlOptions)
```

The same as dropDownList() except the last three parameters have an additional array around them so that a row of select boxes can be rendered.  For example:

```php
$form->dropDownList($model, array(
    ‘anaesthetist_id’,
    ‘surgeon_id’,
    ‘consultant_id’
  ),
  array(
    array(1 => ‘Fred’, 2 => ‘Bob’, 3 => ‘Susan’), // data for anaesthetist_id
    array(1 => ‘Fred’, 2 => ‘Bob’, 3 => ‘Susan’), // data for surgeon_id
    array(1 => ‘Fred’, 2 => ‘Bob’, 3 => ‘Susan’), // data for consultant_id
  ),
  array(
    array(‘empty’ => ‘- Please select’),
    array(‘empty’ => ‘- Please select’),
    array(‘empty’ => ‘- Please select’),
  )
); 
$form->radioButtons($element, $field, $table, $selected_item, $maxwidth, $hidden)
```

Renders one or more rows of radio buttons.

* $model: the element model object
* $field: the field of the element model that the selected value will be stored in
* $table: the table to get the list of buttons from, which must have ‘id’ and ‘name’ fields which are then used to define the radio buttons (see note below for customisation options).
* $selected_item: the id of the button to be selected when the inputs are rendered
* $maxwidth: the maximum number of buttons to list in a single row before a new row is started.  if unspecified or false, all the buttons will be in one row.
* $hidden: whether the radio buttons should be hidden when initially rendered. if set to true, a style=”display: none;” attribute is added to the surrounding div.  This is useful if some groups of radio buttons are redundant if certain other fields have certain properties, allowing you to hide any unnecessary inputs.

Note: by default the $table property will need to contain ‘id’ and ‘name’ fields, but this is customisable.  The radioButtons() method calls:

```php
$element->getFormOptions($table);
```

to get the list of button options.  This method is defined in the BaseEventTypeElement class which all element models inherit from and returns an associated array of key => value pairs.  If desired, this method can be overridden in your element model.

```php
$form->radioBoolean($element, $field)
```

This method is a shortcut that allows you to create a simple set of two radio buttons which are Yes and No (i.e. a boolean).  For this to work the field in your database table must be defined as an integer type, ideally tinyint(1) with a NOT NULL constraint.

* $element: the element model
* $field: the field of the element model that is the boolean

```php
$form->datePicker($element, $field, $options, $htmlOptions)
```

Renders a jQuery datepicker widget.

* $element: the element model
* $field: the field in the model, this should be defined as a date or datetime mysql datatype
* $options: options to pass to the datepicker widget - details for these can be found in the Yii documentation
* $htmlOptions: additional html parameters for the widget - these are also listed in the Yii documentation

$form->textArea($element, $field, $options, $hidden)

Renders a html \<textarea\> field.

* $element: the element model
* $field: the field of the element model that will hold the text
* $options: you must pass ‘rows’ and cols’ in the $options array to define the size of the textarea
* $hidden: whether the input is hidden by default, if true this will add a style=”display: none;” property to the surrounding div

```php
$form->textField($element, $field, $htmlOptions)
```

Renders a html \<input\> field.

* $element: the element model
* $field: the element model field
* $htmlOptions: additional html properties for the \<input\> tag, use of this parameter is detailed in the Yii documentation

```php
$form->checkBox($element, $field, $options)
```

Renders a html \<input type=”checkbox”\> field.

* $element: the element model
* $field: the element model field, should be an integer, ideally tinyint(1) with NOT NULL
* $options: currently unused

```php
$form->checkBoxArray($element, $field, $options)
```

Renders multiple html \<input type=”checkbox”\> fields.

* $element: the element model
* $fields: an array of element model fields to render checkboxes for, should be integers, ideally tinyint(1) with NOT NULL
* $options: an array of options, currently the only option available is ‘column_length’ which defines how many checkboxes to list in a single column before starting a new column

```php
$form->multiSelectList($element, $field, $relation, $relation_id_field, $options, $default_options, $htmlOptions, $hidden)
```

Renders a custom widget that allows selecting multiple items from a dropdown list of options.  To use this you will need:

* a table containing possible options, this can either be in the core application (eg the drugs table) or you can create your own module-specific table with a yii migration
* a one-to-many table which will associate the selected options with your element table

For example, if you wanted to store the anaesthetic agents used in an operation for the “Operation anaesthetic” module tutorial, you might use the core table anaesthetic_agent and create a new table for the details element called et_ophtroperationanaesthetic_details_anaesthetic_agent.

The widget will add each selected item to the dom as a hidden input with the name set to the $field parameter.  To store the data you will need to create a custom afterSave() method in your element model which looks for the values in $\_POST[$field] and creates a row in the table for each selected value (see below the field listing for an example).

* $element: the element model
* $field: the html input field, this will become a hidden input in the dom and will store the ids of each selected item
* $relation: defines the relationship between the element model and the model for the table that will hold each selected item.  Eg using the example tables in the description above, we might define a relation in the ElementDetails model called ‘anaesthetic_agents’ that points to the et_ophtroperationanaesthetic_details_anaesthetic_agent table.  when the update form is loaded for an event, the multiSelectList widget will iterate over every item in this relation so that it knows which items from the list to pre-select.
* $relation_id_field: the field in the related table that references the id of the list item, eg anaesthetic_agent_id
* $options: an associative array of items for the dropdown, in the format id => value
* $default_options: a list of ids of items from $options to add by default when first loading the create form for the element, this might be used to pre-select common anaesthetic agents that are nearly always used for a particular kind of operation
* $htmlOptions: additional html options that can be added to the selectbox as per the Yii documentation
* $hidden: whether the field is hidden by default, if set to true a style=”display: none;” property is added to the surrounding div

An example of an afterSave() element_type model method that will save the data from this widget might look something like this:


```php
  protected function afterSave() {
    if (!empty($_POST['AnaestheticAgent'])) {

      OperationAnaestheticAgent::model()->deleteAll('et_ophtroperationnote_anaesthetic_id = :anaestheticId', array(':anaestheticId' => $this->id));

      foreach ($_POST['AnaestheticAgent'] as $id) {
        $anaesthetic_agent = new OperationAnaestheticAgent;
        $anaesthetic_agent->et_ophtroperationnote_anaesthetic_id = $this->id;
        $anaesthetic_agent->anaesthetic_agent_id = $id;

        if (!$anaesthetic_agent->save()) {
          throw new Exception('Unable to save anaesthetic_agent: '.print_r($anaesthetic_agent->getErrors(),true));
        }
      }
    }
}
```

```php
$form->dropDownTextSelection($element, $text_field, $options)
```

Allows you to create a dropdown \<select\> list containing strings of text which when selected get added into another \<textarea\> form input.  The value of the \<select\> is never saved back to the database, it’s simply used as quick text-selection widget.

* $element: the element model
* $text_field: the id of the textarea field to send the text to
* $options: a list of options for the dropdown

These are just the currently supported form input methods.  These are defined in protected/components/BaseEventTypeCActiveForm.php which is maintained by the core team.  You can of course implement your own custom form widgets, or request new field types to be added by the core team.  The advantage of using these module API methods is that the styling and html is all handled automatically and in a manner consistent with the current OpenEyes look and feel without you even needing to think about the styling or the html layout.

### Module-specific styling and Javascript

Adding your own custom CSS and javascript for your module is very straightforward.

Any javascript files placed in the js/ directory of your module will automatically be loaded for any controller actions executed within your module.

Similarly, any css placed in the css/ directory of your module will automatically be loaded whenever any views in your module are loaded.

### General notes on the OpenEyes module architecture

The controller for your module inherits from BaseEventTypeController which conveniently gives you create, update and view methods which work automatically out of the box with the fields you’ve defined for your element_types.  This means creating simple form-based modules is very quick and easy and the views for which can be just a handful of lines.  The core team is very keen to keep this workflow simple so if there is anything we can add to it to make module development quicker and easier please let us know.

Browsing the core controller BaseEventTypeController.php will give you some insight into how the module architecture works.  You can override any of the methods in this controller in your module controller if you need to do something special, but we would prefer that you contact the core team beforehand to see if there is a way we can implement what you need generically so that it benefits all users of OpenEyes rather than just being specific to one module.

Browsing the BaseEventTypeController, you will notice there are the concepts of ‘default’, ‘non-default’ and ‘optional’ element types.  Default element types are always loaded into the form when you create a new event, non-default and optional element types are not included by default.  Non-default element types are currently in use in the Operation node module, where we have the concept of procedure-specific element types.  Each procedure has a corresponding element type which is loaded into the form when the procedure is selected.  This functionality is entirely module-specific, but serves as a useful example if you want to achieve something similar in one of your own modules.  Upcoming modules to be built by the core team will include an example of optional element types, allowing users to add new elements to the form simply by clicking on placeholders at the bottom of the page.