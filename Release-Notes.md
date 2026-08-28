# OpenEyes v7.0

OpenEyes 7.0 introduced new functionality for pharmacy dispensing, document import, PAS integration and clinical workflows, alongside an updated visual design and broader support for medical device integrations. The release also incorporated subsequent improvements and important fixes relating to patient data integrity, security, interoperability and system performance.

## New Features

- Added a **Pharmacy Worklist** for electronic secondary-care dispensing, including electronic signatures for prescription fulfilment roles.
- Added transfer of **target refraction** from Surgical Management into Biometry, Operation Notes and the Whiteboard.
- Added the ability to import **PDF and image documents into patient records** through an API or file-drop process.
- Added import of **patient contacts from PAS**.
- Added a new **Lid Lesion EyeDraw doodle** to the Lacrimal Examination element.
- Added support for locally configured **Generic event types**, allowing organisations to create simple comment-based events such as telephone logs.

## Improvements

- Expanded DICOM integration to support encapsulated PDFs and images from a wider range of compatible medical devices.
- Introduced an updated visual style across OpenEyes.
- Added the ability to sign auto-generated prescriptions and correspondence from Operation Notes.
- Improved Worklist Manager performance for installations with large numbers of worklists.
- Improved PAS and HL7 integration handling, including patient merge and appointment processing.
- Improved the Document Upload API to support migration of historic records, including an optional retrospective event date.
- Improved Virtual Review usability, including automatic sizing of clinical notes and scratchpad fields.
- Improved support for data migration from other electronic medical record systems.

## Important Fixes

- Corrected a critical PAS integration issue that could remove patient contact information originally recorded in OpenEyes when demographic updates were received from PAS.
- Added a safety check to prevent an Examination being started where the patient selected in the Worklist Manager did not match the patient record that had been loaded.
- Corrected Strabismus copy-forward behaviour where data could be moved from an earlier Examination rather than copied into the new event.
- Corrected SQL injection vulnerabilities identified through penetration testing.
- Updated the Yii framework to address the high-severity **CVE-2023-47130** vulnerability.
- Corrected an issue where institution-specific system settings could incorrectly be applied across all institutions.
- Corrected AMD National Ophthalmology Database audit export handling where free-text fields could result in patient-identifiable information being included in an export, and applied an additional Payload Processor security update.
- Corrected patient merge failures affecting some PAS-integrated workflows.
- Corrected Document Upload API error handling so that failed uploads do not leave an empty event without reporting the failure.
---

# OpenEyes v6.8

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

