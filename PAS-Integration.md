I have tweaked the patient/search code to resolve a minor issue relating to 'gender'.

I have spent some time understanding the PAS link, the PAS itself, and the gnarly joins used to pull patient information from a variety of tables.

There is a remaining bug which affects searching for patients who have changed their name.

A lookup table in the PAS itself (LIB003_LOOKUPCODE) contains the possible values of the SILVER.SURNAME_IDS.SURNAME_TYPE field.  These are:

* A1 = Alias name
* AL = Alias name
* SB = Surname at Birth
* PR = Previous Name
* NO = Normal Name

('AL' isn't actually listed, but is used in the SURNAME_IDS data, presumably a misspelling)



We're currently getting a bug whereby:

* Search for a user using their firstname and maiden name
* Receive back: Nothing

* Search for the same user using their firstname and married name
* Receive back: An entry consisting of the firstname and the maiden name

Arguably what our PAS database queries should be doing is searching on ANY value of SURNAME_TYPE, then for each matching RM_PATIENT_NO return just the surname entry which has a 'SURNAME_TYPE' of 'NO'. The following Oracle/SQL achieves this by putting the restriction on the SURNAME_TYPE in the right place.  


    SELECT "t".RM_PATIENT_NO, "t".SEX, TO_CHAR("t".DATE_OF_BIRTH, 'YYYY-MM-DD') AS DATE_OF_BIRTH, SILVER.SURNAME_IDS.*, SILVER.NUMBER_IDS.* FROM SILVER.PATIENTS "t"

    LEFT OUTER JOIN SILVER.SURNAME_IDS ON "t".RM_PATIENT_NO = SILVER.SURNAME_IDS.RM_PATIENT_NO
    LEFT OUTER JOIN SILVER.NUMBER_IDS ON ("t".RM_PATIENT_NO = SILVER.NUMBER_IDS.RM_PATIENT_NO)

    WHERE RM_PATIENT_NO IN (SELECT RM_PATIENT_NO FROM SILVER.SURNAME_IDS WHERE (Name1 LIKE '[ENTER THE FIRSTNAME HERE]' OR Name2 LIKE '[ENTER THE FIRSTNAME HERE]'))

    AND RM_PATIENT_NO IN (SELECT RM_PATIENT_NO FROM SILVER.SURNAME_IDS WHERE Surname_ID LIKE '[ENTER EITHER MAIDEN OR MARRIED NAME HERE]')

    AND SURNAME_TYPE='NO';

(returns entries for either maiden or married name, but consistently returns them with the married name).

We have some specific example data to replicate this issue, but I shan't include them here.  

The way that patients are currently modelled in OpenEyes doesn't support either multiple patient records with the same RM_PATIENT_NO, or (a better idea) modelling multiple surnames for a patient. It seems likely we will want to use a query like the above, but also return the list of previous surnames so that we can store these in a separate table in OpenEyes related to Patient.  This is because we'll probably want to display previous surnames in one form or another.  Now that I have my head around the integration and why we were getting strange results Paul has asked me to park implementing such a solution (and also pagination of result) as the exact nature of the solution has UX implications which we'll address in due course.  Therefore I've documented the above so I can remember what was in my head when I looked at it.  