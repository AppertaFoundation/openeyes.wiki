# USER TABLE
### Basic data for all users
user_id  
username - need field limitations from Ashley (size, characters, etc.)  
active - boolean for active/archived users  
first_name  
last_name  
display_name - forename + surname, but can be customised based on user's request  
password - only used for single-user installation, otherwise login will be LDAP-based  
salt - also only used for single-user installation  

# USER_CONTACT TABLE
### Users may have a contact row, but may not
user_id  
contact_id - foreign key for contacts table

# USER_SCANNER TABLE
### Users may have a scanner that they use to provide documentation
user_id  
scanner_id - identifier for a scanner machine's folder that the scanner uses