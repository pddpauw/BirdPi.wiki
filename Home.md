# 1. Links
original repo: https://github.com/mcguirepr89/BirdNET-Pi

installation guidelines: https://github.com/mcguirepr89/BirdNET-Pi/wiki

# 2. Bulk uploading your observations
Manual for Bulk Importing your BirdNet data to waarnemingen.be (or observations.org).
Use this carefully!  Don't blindly bulk upload your date.  Check your observations and for uncommon or rare species, always check the audio files.  Especially in the lower and higher frequencies, errors (= false positives) might occur.  In case you're not confident, then don't upload.
Be careful for single observations or rare species with only medium confidence level (everything < 95%).

1)	Download data from your BirdNet Pi device
(Tools -> Database Maintenance; select period, and then export as csv file).
Remove all duplicates (e.g. per day) with automatic filtering.

2)	Adjust your Excel settings (important, needed for Europe!)
This will allow for correctly exported CSV file with comma’s.
* Select File > Options > Advanced.
* Clear the check box 'Use system settings'.
* Set 'Decimal separator' to a point (dot), and 'Thousands separator' to a comma.
* Click OK.

3)	Create a new, correctly formatted excel file.
Suggest you make a master xls file which you can re-use at a later stage.
Formatting as per addendum.

4)	Export your file as CSV
5)	Import your files in observations.org:
for BE, this would be via this link: https://old.waarnemingen.be/import/ebird_import.php
for other locations, this could be: https://old.observations.org/import/ebird_import.php
change the first part of the url (observations.org) if needed

6)	When done, set your Excel settings back to the original settings:
* Select File > Options > Advanced.
* Tick the check box 'Use system settings'.
* Click OK.

 
The eBird import file has 23 columns :
if you want to create a similar file to upload your data filed in another system.
Make sure you have the same number of colums. The column devider is ','
Columns in red must be filled
1. `Submission ID    , can be any number,text. is used to make a record unigue together with species, date and your user id. You can use your own codes`
1. `Common Name   , not used`
1. `Scientific Name   , used to select the species in [observation.org](https://observation.org/)`
1. `Taxonomic Order , not used   `
1. `Count                 , number of individuals`
1. `State/Province    , not used`
1. `County               , not used`
1. `Location_id    , not used`
1. `Location             , not used`
1. `Latitude             , lat in decimal for example 52.0181171`
1. `Longitude          , lon in decimal for example 4.3786526`
1. `Date                 , used in format mm-dd-yyyy`
1. `Time                 , used in format hh:mm AM or PM for example 01:00 PM`
1. `Protocol             , only used for ebird to create checklists for protocol 'eBird - Stationary Count'`
1. `Duration (Min)    , only used for ebird to create end time for checklists`
1. `All Obs Reported   , only used for ebird imports`
1. `Distance Traveled (km)  , not used   `
1. `Area Covered (ha)         , not used   `
1. `Number of Observers     , not used`
1. `Breeding Code              , used see other table for possible codes`
1. `Observation Details       , not used`

1. `Species Comments        , used in observation remarks`
1. `Checklist Comments      , used in checklist comments if protocol =   'eBird - Stationary Count'   `
1. `ML catalog number        , not used   `

Mandatory fields: Submission ID, Scientific Name, Count, Latitude, Longitude, Date, Time

Possible eBird breeding codes:
1. NY Nest with Young
1. NE Nest with Eggs
1. ON  Occupied Nest
1. FL   Recently Fledged young
1. FY   Feeding Young
1. FS   Carrying Fecal Sac
1. CF   Carrying Food
1. UN  Used Nest
1. DD  Distraction Display
1. PE   Brood Patch and Physiological Evidence
1. NB  Nest Building
1. CN  Carrying Nesting Material
1. B    Wren/Woodpecker Nest Building
1. T    Territory held for 7+ days
1. C   Courtship Display or Copulation
1. N   Visiting probable Nest site
1. A   Agitated behavior
1. P   Pair in Suitable Habitat
1. M  Multiple (7+) singing males
1. S7 Singing Male Present 7+ Days
1. S   Singing male
1. H   In appropriate habitat
1. F   Flyover
