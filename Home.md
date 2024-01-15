# 1. Links
original repo: https://github.com/mcguirepr89/BirdNET-Pi

installation guidelines: https://github.com/mcguirepr89/BirdNET-Pi/wiki

# 2. Monitoring of multiple remote devices, connected over 4G
this section describes the setup for a remote installation which we are testing as we speak

## Hardware
### Raspberry pi
the raspberry pi as a Pi5 (4G RAM), in a standard case with fan

### Microphone
each Pi has cheap DIY microphone with AOM capsule (couple of Euros) connected to USB audio adapter (Adafruit, 7 Eur).  Comparison to high quality Rhode microphone is described [here](https://github.com/mcguirepr89/BirdNET-Pi/discussions/1092) 

### 4G connection
the Pi5 is connected over WiFi with a LTE 4G router (USB stick).  This is probably not to most energy efficient approach: best option would be to connect with the 4G dongle over USB, thus taking out the WiFi of the Pi and the WiFi of the 4G dongle.  Potential (energy) optimization possible here, but for now we -and as we had this piece of hardware around- we continued with this set-up.
The dongle has SIM cards that work with multiple providers which should help in areas where there is limited connection (so if only one provider is available in that area, this one can used at least).

### Power
through testing, we found out that this installation requires approx 7W power.
We will supply this with a solar panel and battery system.  The solar panel should be sufficient to charge the battery throughout the day and deliver some additional power for the Pi.  We managed to get some old 250Wp panels.
We have one panel, one battery and one solar charger per Pi. The battery should have enough capacity to cover for at least 24hours, so in case of a 12V battery, you would need approx 20Ah.

![image](https://github.com/pddpauw/BirdPi/assets/148589775/5fc632cb-c98b-4a76-aabd-a1deba6996b6)

The solar charger has several USB outputs (make sure those have sufficient power, preferable 3A per port), and the Pi and 4G dongle are connected to those outputs.

## Website Access
this was probably the most difficult and tricky part of the entire installation,

# 3. Bulk uploading your observations
Manual for Bulk Importing your BirdNet data to waarnemingen.be (or observation.org).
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
5)	Import your files in observation.org:
for BE, this would be via this link: https://old.waarnemingen.be/import/ebird_import.php
for other locations, this could be: https://old.observation.org/import/ebird_import.php
change the first part of the url (observation.org) if needed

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
