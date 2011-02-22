I have tweaked the patient/search code to resolve a minor issue relating to 'gender'.

I have spent some time understanding the PAS link, the PAS itself, and the gnarly joins used to pull patient information from a variety of tables.

There is a remaining bug which affects searching for patients who have changed their name.

A lookup table in the PAS itself (LIB003_LOOKUPCODE) contains the possible values of the SILVER.SURNAME_IDS.SURNAME_ID field.  These are:

A1 = Alias name
AL = Alias name
SB = Surname at Birth
PR = Previous Name
NO = Normal Name

('AL' isn't actually listed, but is used in the SURNAME_IDS data, presumably a misspelling)
