# Introduction

This page is intended to capture ideas and discussion points around the worklist functionality, and the direction this feature is intended to take at the time of implementation.

## Automatic Worklists

### Administrative tasks

#### End Date

We should be able to end an automatic worklist so that no more worklist instances are generated. This will be useful as clinic sessions are reorganised. Need to consider the following:

1. Whether patients that are on worklists past the end date should/could be moved to a new clinic. (suspect it would be too complicated to anticipate what this should look like, and it will be better to simply remove all)
1. Whether a report of affected patients/worklists should be generated when this is done.
1. Whether worklists after the end date should be deleted, or simply disabled. (deleted is probably better)

#### Clone Worklist

When many worklist definitions are quite similar (using the same attribute with different values as primary driver to distinguish them), a clone mechanism would be extremely useful.

#### Delete Patient from Worklist

A manual intervention for removing patients through the admin interface rather than needing to construct a PASAPI delete request.

#### More sophisticated RRULE definition

In the future, the ability to combine RRULEs would provide more sophisticated repetition rules. There are examples of this in calendar applications and the like which we can take our cue from, but this should probably be driven by user demand.

Perhaps the addition of the ability to simply specify particular dates for ad hoc clinics will be useful.

#### Deleting individual instances

Occasionally clinics may be cancelled, and one would want to reflect that in the UI ... these could either be individually renamed to display as cancelled, or they could actually have a property that marks them as cancelled to prevent the processing of any further messages that might add patients to them.

#### Pagination

The instances generated for a definition should be paginated when displayed in the admin screen.

#### Manual appointment management

For sites without their own external system, being able to actually add patients directly to worklists will be helpful. Potentially there's benefits to doing this on automated worklists, so that they don't have to be created for each date there's a clinic.

### UI

#### Viewing future (and maybe past) clinics

At the moment, the rules of what clinics are displayed is governed by a global setting of how many days in the future we render. It would be useful to provide a navigation mechanism on the front end to allow users to browse future clinics. Possible approaches are:

1. A calendar widget that the user can select a date from and all relevant worklists are rendered.
1. Next/Previous navigation where the user can an individual worklist forward or back to the next/previous instance of the worklist for the definition.
1. Click on the definition and see a list of dates that the clinic will occur on, and the user can click on an instance from there.

#### Viewing additional Patient information

Various requirements are bound to arise regarding showing more patient information directly from the dashboard list of patients in a clinic:

1. Clinical (Medical) information. The most flexible option for this would be to allow the use of the various shortcodes that are defined for correspondence. This is also the approach used for patient ticketing. A separate consideration is whether this should be displayed as a column, or as an expandable row of information below the patient entry in the table (or some other approach). Its worth considering the concept of defining a patient summary widget that is easily accessible based on the current view context. This might be displayed on all patient pages, but could also be leveraged in the context of the worklist display.
1. Clinic (worklist relevant) information. The idea behind this is more of a scratchpad of collecting notes on the patient that are relevant to the current visit (and specifically in the context of the patient clinic visit that is represented by the entry in the worklist). i.e. A nurse can record that they've not had the opportunity to record IOP, and could someone do so when they are next free. Similarly to the idea of a clinical summary widget though, this scratchpad would have a use beyond the worklist dashboard view, and therefore it might be more sensible for worklists to simply be able to display scratchpad information once its defined in the system more generally.
1. Adding structured data to the worklist entry. The most obvious suggestion here would be to be able to mark a patient as arrived or at a certain stage through their clinical pathway. The latter option leads to a much bigger conversation as to how clinical pathways are understood in the system, and in theory should be something that could be inferred from the data recorded in OE on the day of the worklist. But potentially a short term drop down that could be defined independently could provide utility prior to being able to manage the pathway through all the data being recorded on the patient.

### Development/Safety

#### Default Values

Certain data items are required for mapping of information to work properly. For example, every address requires it maps to a valid country. Mapping to a default country if its not provided may be a useful feature, and similarly there may be other data elements that would benefit from this.

#### Core API

So far only PASAPI has been developed to receive information for worklist entries. A core API should be defined that doesn't rely on external id mappings. If this is done, the structures should be suitably consistent so that where possible the same XML can be used. It's not currently clear whether this will ever really be necessary, and the core API itself is a bit neglected at the moment.

#### Test coverage

The tests can always be improved, but specifically at the moment we've not had the opportunity to implement automated UI tests.

## Manual Worklists

The work for this was put on hold, it would be good to move this forward to allow users to track patients in their own lists in the future.