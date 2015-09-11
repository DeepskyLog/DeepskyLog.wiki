# Purpose of the program

http://www.deepskylog.org is a free online open source application to easily enter your visual deepsky and comet observations, including sketches or drawings. Because your observations are available online and multiple observers add their observations to the same database, http://www.deepskylog.org is also a program with which you can compare valuable information like what can be seen of a specific deepsky object with different telescope apertures, how much can be seen from a truly dark site and other interesting things for the active deepsky observer.

With http://www.deepskylog.org one can easily keep together observations and observation lists of deepsky objects in pdf, make starmaps, search for object information etc. to prepare your next observing night!

# HOWTO

## Functions available to all users

> The functions below are only for the **deepsky module** of DeepskyLog. Information about the comet module will be available soon.

### Overview of all observations

#### List mode

The entrance page of http://www.deepskylog.org gives an overview of all observations entered in DeepskyLog during the last year. This means: all observations entered in DeepskyLog, counting 1 year backwards from the current date. You can also see this overview by clicking on **Year of observations** in the left menu under **View**. Older observations are still kept in the database but are not shown by default, due to performance reasons. If you like to include these observations too, one should click on **All observations.** It's clear that generating this overview takes a bit longer because the number of observations is much bigger.

Each time a user of http://www.deepskylog.org adds an observation to the database, this observation is put on top of the list of the observations of the last year. This means that this list is not automatically sorted on the real observation date because some observers enter their observations (much) later.

!last_year.gif!

The table contains the following fields:

   * Object name: the object seen by the observer
   * Constellation: the constellation in which the object lies
   * Observer: the observer who did the observation
   * Instrument: the instrument with which the observation was done (name + aperture)
   * Date: the observation date
   * D: a link towards the details of the observation together with a drawing (if available)
   * AO: a link towards a comparison between the observation and all available observations of the same object

> By default, this list is sorted on the date of observation submission. If you like to sort on a different column, you should click on the **arrows left and right of the column names** on which you like to sort

> Observations older than 1 year are still kept in the database but they are only visible by clicking on **All observations** (in the menu at left) and are not listed in the table with Year of observations by default!

At the end of each line of an observation, you can click on **D** to display the observation **details** of that specific observation (together with a drawing or sketch when available) or you can compare this observation with all observations of the same object ( **AO**).
> If you immediately want to see the details of a particular observation in the table, you can **click on the x-sign in front of the observation** to show the details of the observation. The details of the observations are shown on a yellow background. Clicking on the minus sign in front of the observation or clicking on the x-sign in front of another observation, closes the details of the current observation. The tooltip also shows the number of observations of the deepsky object available in the database: e.g. Seen: X(14) means that the current deepsky object was already seen 14 times.

> Logged in users can see a + sign in front of some objects. This means that they've already seen that particular object.

!detail_observation2.gif!

> If you want to see the next page in the list of observations, you should click on the *single arrows at the top of the table* or the *double arrows at the top of the table* to jump to the end of the table with observations. You can also jump to a specific page by entering the *page number* followed by enter in the textbox above the table.

At the top of the table, at right, the total number of English observations made by all observers during the last year is shown, followed by the number of observations in all languages, together with the number of pages the table consists of. By default, only English observations are shown. If you like to see the observations in other languages too, you can click on *Show all languages*. You can turn back to English observations only by clicking on *Only show observations in English*.

> If no English observations were found, a message appears: Sorry, your query did not yield any results (selected languages). By clicking on *Look again, using all languages*, you can show all observations in other languages too or you can click on *Set up a detailed search* to get an extended form to search for other deepsky observations

#### Compact mode

Apart from a table view with all observations, one can get a so-called compact mode by clicking on *Compact* at top of the table with observations. Now, apart from the basic details of the observations, also the descriptions (together with the optional drawing) are shown. With this mode one can easily go through all observations at once without having to click on the details of each observation seperately. You can turn back to the table view by clicking on *List* at the top of the table.

!compact_mode.gif!

#### Download pdf-file

Below the table of all observations, you can click on *Download pdf-file.* A pop-up screen appears into view in which you can enter the title of the pdf document which should be generated. Afterwards, a nice and clean pdf document shows all selected observations (one observation per page) together with for each observation the name of the observed deepsky object (in bold and bigger font), followed by the details of the observation (including any drawing).

#### Download csv-file

Below the table of all observations, you can click on *Download csv-file*. This generates a Comma Separated Value file with all information about the selected observations. This CSV-file is a file with for each observation one line in which the fields are separated by semicolons. You can use this file to import observations into a spreadsheet or to use it as a backup of your observations.

#### Download comast-file

If you click on *Download comast-file*, an XML-file is downloaded which contains all data of all the selected observations in the COMAST-format. With this file you can export observations and read them back into other computer programs which support the COMAST-standard for the transfer of astronomical observations. At the moment of writing, these are i.e. Eye&Telescope (commercial, demo-version for download at http://www.eyeandtelescope.com/) and ObservationManager (free, download at http://observation.sourceforge.net/en/). More information about the COMAST-standard: http://observation.sourceforge.net/comast

#### Filter objects

Below the table of observations, you can click on *Filter objects*. to filter out all the objects from the observations. You get a table view with names, constellations, magnitudes, surface brightnesses and the object types of all objects in the observations table. Objects with more than one observation are only displayed once in the filtered table of objects! Just like the table of observations, you can sort on the different tables or you can through it by clicking on the arrows above and below the table of filtered objects.

#### Perform another search

With *Perform another search*, below the table, you can get a form in which you can search to specific observations in the database. You will find more help elsewhere in this manual.

#### Extra functionalities for registered users

As a registered and logged-in user, you get more functionalities like the *MO* mode (my observations) to compare a specific observation with all your observations of the same object and the *LO* mode (last observation) in which you can compare your last observation of the same object.

Registered users can also click on *Compact LO* above the table to get an overview in 2 columns, with at left the observation and at right (if you have observed the same object already) your last observation (instrument, date and description) as a comparison. This Compact LO mode let you easily compare observations with your most recent observations of the same objects.

You can also limit the observations to the languages you have selected in your personal profile (Add / Change > Personal information). You can limit the results by clicking on *Only show observations in my selected languages* above the table of observations.

#### Search for observations

To search for specific observations, you need to click on the Search Observations button in the left menu. You get an extensive search form in which you can enter the restrictions for the eventual results of your query. The form consists of 4 parts, separated by horizontal rulers:

> 1. Restrictions of the object, type, constellation, magnitude etc.
> 1. Restrictions of the observer, instrument and date
> 1. Restrictions of the observing location
> 1. Restrictions of the language, description and visibility of the object

If you fill in one or more fields in the form, the list of results is restricted to those observations which match all of your restrictions. The more fields you fill in, the less observations you get in general.Some examples: 

#### Search for all observations of M 3 with an instrument smaller than 10 inches

> * Select *M* in the dropdown box next to *Object name* and enter *3* in the textbox below
> * Enter *10* as the *Maximum instrument diameter* and select *inch* in the dropdownbox next to it
> * Push the *Submit Query* button

With this query, you can easily get an idea of what can be seen with a certain instrument diameter. 

#### Search for all observations of planetary nebulae with the description "central star" filled in

> * Select from the dropdownbox *Type Planetary Nebula*
> * Fill the textbox *Description* with the text *central star*
> * Click *Search Observations*

You get an overview of all observations of planetary nebulae, containing the word ''central star'' in their description. This query can be interesting to get an idea of all planetary nebulae of which the central star may be visible with amateur telescopes.

> If someone entered ''the central star was not seen'' in his description, the observation is also taken into the list of results!

### Read the details of an observation

To read the details of an observation, one should click on *Details* (in List mode) of *D* (in Compact mode) at the end of the line of a specific observation. You get a page with all details of the observed deepsky object, followed by all the details of the selected observation (observer, object, location, instrument, description (together with an optional drawing), etc.)

