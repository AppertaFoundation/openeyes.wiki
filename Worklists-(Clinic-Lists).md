_Note Worklist functionality is forthcoming under the feature/worklists branch. Current target release is 1.15_

# Introduction

Worklist functionality has been introduced to provide the ability to create lists of patients that users can easily access from the front of OpenEyes. It takes two guises, that of manual worklists that can be managed by individual users, and automatic worklists, which requires a integration work with external systems to populate worklist(s) with patients.

Please also take a look at the [roadmap discussion](https://github.com/openeyes/OpenEyes/wiki/Worklist-Future-functionality) page to see what's missing or under consideration.

# Manual Worklists

This functionality has not been completed at the present time, and the functionality is stubbed out in the code base. This will be developed in the future if sufficient demand arises.

# Automatic Worklists 

Automatic Worklists are defined through the admin screen. The basic model of an automatic worklist is defined by the frequency with which it repeats, and various mapping attributes that can be used to filter patients into the correct Worklist on any given day. 

## Frequency

Under the hood, the Automatic Worklist repetition is defined by an RRULE. The intent of using this approach is to provide for ultimate flexibility going forward. However at the time of writing, only fairly basic RRULE frequency is supported, whereby the weeks of the month can be picked, and the days of the week. Once a Worklist Definition is created, the mapping attributes should be defined.

## Mapping Attributes

Each Worklist Definition can have zero or more Mapping Attributes defined for it. These are keyed by a name, and can either accept any value, or are restricted to specific values. In this way, it's possible to both provide information about a patient entry (for example whether they have arrived or not), as well as provide information about the appointment to filter the patient to the correct list.

## Generating the Worklists

Once a definition is complete, the individual worklist instances (i.e. the worklist entry for a particular day) must be generated. There is an option to do this from the admin screen for the new definition, but for ongoing support, a scheduled job running the command is recommended:

`./yiic generateworklists`

## Integration

When occasion demands it, a core API will be created to allow direct API calls to specify Worklist Patient entries. However at the moment, the primary demand for this functionality is from installations that are using the PASAPI module. This module is currently outside of the core product, and can be found [here](http://github.com/across-health/PASAPI).

## Configuration

There are a number of configuration options that are defined for the worklist functionality. These are listed in the sample common config file in the code. But for completeness a summary is provided here as well:

* worklist_dashboard_future_days - how many days in the future should be shown on the dashboard for users
* worklist_dashboard_skip_days - which days to ignore when working out the days in the future to show worklists from. Particularly useful if there are no worklists at the weekend.
* worklist_default_start_time - the default start time for new automatic worklists
* worklist_default_end_time - the default end time for new automatic worklists
* worklist_default_pagination_size - the number of patients to display per page on the dashboard widget for each worklist
* worklist_default_generation_limit - how far into the future should worklist instances be generated. Should be greater than the appointment booking horizon being used so that appointments can be captured appropriately.
* worklist_show_empty - whether worklists without patients attached to them should be shown.
* worklist_allow_duplicate_patients - if this is true, patients can appear in the same worklist more than once.
* worklist_ignore_date - appointments received before this day will not cause an error if an appropriate worklist cannot be found. useful when dealing with automatic HL7 messages generating API calls that may drag in old appointments.