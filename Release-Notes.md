# Version 6.8

OpenEyes 6.8 introduced new messaging, examination autosave and Visual Fields functionality, alongside improvements to worklists, multi-tenant configuration and the underlying platform. The release also incorporated a range of maintenance updates addressing important functional, data integrity and security issues.

## New Features 

* Added Shared Mailboxes, allowing messages to be sent to and managed by groups of users. 
* Added automatic saving and restoration of in-progress Examination events, allowing users to resume work following interruption or logout. 
* Added support for manual creation of Visual Field events. 

## Improvements

* Expanded shared configuration options for multi-tenant installations. 
* Improved the Worklist Manager, including clearer indication when worklist steps contain comments. 
* Improved automatic sizing of text and comment fields. 
* Added Oculoplastics EyeDraw improvements, including an Epiphora doodle. 
* Increased supported ranges for Retinoscopy and IOL powers. 
* Updated the underlying platform to PHP 8, Ubuntu 22.04 and MariaDB 10.6. 
* Added an option to restrict editing of patient identifiers to administrators. 
* Added an option to simplify the Follow-up interface by hiding site, subspecialty and context selections where they are not required. 
* Improved Document event handling by requiring users to explicitly select a document type. 
* Added administration of contact email addresses and mobile telephone numbers. 
* Improved Messaging performance and mailbox handling. 
* Added additional administration options for Intravitreal Injections and Cataract target refraction. 
* Added an option to remove the COVID-19 additional consent section from Consent Form printouts. 
* Added a simplified Outcome Details correspondence shortcode and support for Haag-Streit Lenstar biometry reports. 

## Important Fixes

Important Fixes
* Corrected Messaging issues that could cause the mailbox screen to crash or prevent message read/unread status from being tracked correctly. 
* Corrected an issue that could prevent patient searches from being sent to the PAS. 
* Corrected a critical Medication Management issue where stopped medications could disappear from the patient summary or continue to appear as current in subsequent examinations. 
* Corrected a security issue that could allow an institution administrator to assign themselves global system administrator permissions. 
* Corrected Visual Acuity and Near Visual Acuity copy-forward behaviour that could remove readings from the original examination instead of copying them. 
* Corrected a Freehand Drawing issue that could result in links to saved drawing files being lost. 
* Corrected an issue where IOP values could be unavailable from the IOP element and IOP History. 
* Corrected consent signatory attribution where PIN signing was disabled. 
* Added a safety check to prevent an Examination being started where the patient selected in the Worklist Manager did not match the patient record that had been loaded. 

