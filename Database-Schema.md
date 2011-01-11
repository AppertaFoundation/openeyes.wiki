# NEXT_OF_KIN TABLE
**Store contact details for next of kin**  
id  
title  
first_name  
last_name  
address1  
address2  
city  
postcode  
country  
phone_id  
* map to phone table

# PATIENT TABLE
**Basic info for all patients**  
id  
pas_key  
* unique identifier for PAS (may be null)  
title  
first_name  
last_name  
dob  
gender  
hos_num  
nhs_num  
address1  
address2  
city  
postcode  
country  
email  
past_medical_history  
* can be edited manually  
* when diagnoses are added, amends uses SnoMED codes for diagnoses, procedures, and drugs  
past_ophthalmic_history  
* same rules as past_medical_history  
drugs
* current prescriptions (will use SnoMED codes)  
allergies
* current allergies (will use SnoMED codes)  

# PATIENT_COMMENTS
**Store comments about a patient**  
patient_id  
comments  
* text field to store any relevant comments for a patient

# PATIENT_PHONE
**Store phone number relation for patients**  
patient_id  
phone_id

# PATIENT_NEXT_OF_KIN
**Store next of kin relation for patients**  
patient_id  
next_of_kin_id  
relationship  
* 'Cousin','Daughter','Father','Friend','Mother','Neighbour','Other','Parent/Guardian','Partner','Sibling','Son','Spouse'

# PHONE
**Store phone number and type**  
id  
number  
type  
* mobile, work, home, other

# USER TABLE
**Basic data for all users**  
user_id  
username  
* need field limitations from Ashley (size, characters, etc.)  
active  
* boolean for active/archived users  
first_name  
last_name  
display_name  
* forename + surname, but can be customised based on user's request  
password  
* only used for single-user installation, otherwise login will be LDAP-based  
salt  
* also only used for single-user installation  

# USER_CONTACT TABLE
**Users may have a contact row, but may not**  
user_id  
contact_id  
* foreign key for contacts table

# USER_SCANNER TABLE
**Users may have a scanner that they use to provide documentation**  
user_id  
scanner_id  
* identifier for a scanner machine's folder that the scanner uses