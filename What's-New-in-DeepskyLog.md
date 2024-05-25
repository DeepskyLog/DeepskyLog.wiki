# DeepskyLog 2024.3

+ Fixed problems when adding new objects
   + Position angle is not needed anymore
   + After adding a new object, you will see the details of the new object
   + An administrator saw a page with only the title, instead of all the details of the object.

# DeepskyLog 2024.2

+ Use mailgun to send mails.  This should fix the problem with the mails that are not received after registering or when trying to reset your password.

# DeepskyLog 2024.1

+ Update to be able to use PHP 8.3
+ Fix the twitter feed 

# DeepskyLog 2019.2.1

+ Issue [#772](https://github.com/DeepskyLog/DeepskyLog/issues/772): Responsive design not working on iPhone

# DeepskyLog 2019.2

+ Issue [#766](https://github.com/DeepskyLog/DeepskyLog/issues/766): Add a night mode CSS

[![DeepskyLog Night Mode](http://img.youtube.com/vi/Ds34zGLV2Bo/0.jpg)](https://youtu.be/Ds34zGLV2Bo)


# DeepskyLog 2019.1

+ Issue [#764](https://github.com/DeepskyLog/DeepskyLog/issues/764): Deepsky Stars for Herschel400-II not working

# DeepskyLog 2018.11

+ DeepskyLog adds a new overview page showing the drawings of of given observer: Watch the movie!

[![Showing more information in the statistics page](http://img.youtube.com/vi/-a20TorYRnI/0.jpg)](https://youtu.be/-a20TorYRnI)



# DeepskyLog 2018.10.2

+ DeepskyLog shows more information on the statistics page: Watch the movie!
[![Showing more information in the statistics page](http://img.youtube.com/vi/MIoqFE8m7tQ/0.jpg)](https://www.youtube.com/watch?v=MIoqFE8m7tQ)

+ Issue [#747](https://github.com/DeepskyLog/DeepskyLog/issues/747): More information on the statistics page

# DeepskyLog 2018.10

+ Add binoculars with changeable eyepieces and other improvements when adding instruments: Watch the movie!
[![Adding binoculars with exchangeable eyepieces in DeepskyLog 2018.10](http://img.youtube.com/vi/L6WINmQZ38U/0.jpg)](https://www.youtube.com/watch?v=L6WINmQZ38U)

+ Issue [#743](https://github.com/DeepskyLog/DeepskyLog/issues/743): DeepskyLog should allow binoculars with changeable eyepieces

# DeepskyLog 2018.9

+ Integration with lightpollutionmap.info: Watch the movie!
[![Integration with lightpollutionmap.info](http://img.youtube.com/vi/DKP445fPv3Q/0.jpg)](http://www.youtube.com/watch?v=DKP445fPv3Q)

+ DeepskyLog 2018.9 is also available in Spanish: Watch the movie!
[![DeepskyLog 2018.9 is also available in Spanish](http://img.youtube.com/vi/glskNeCP0mQ/0.jpg)](http://www.youtube.com/watch?v=glskNeCP0mQ)

+ Issue [#711](https://github.com/DeepskyLog/DeepskyLog/issues/711): Add estimate of sky quality from www.lightpollutionmap.info to the location page. 
+ Issue [#731](https://github.com/DeepskyLog/DeepskyLog/issues/731): Adding a location does not work at all
+ Issue [#730](https://github.com/DeepskyLog/DeepskyLog/issues/730): Adding new observing location: Google maps crashes when scrolling
+ Issue [#364](https://github.com/DeepskyLog/DeepskyLog/issues/364): Translate the new strings for DeepskyLog 5.0.
+ Issue [#419](https://github.com/DeepskyLog/DeepskyLog/issues/419): Think of a way to make translation of DeepskyLog easier.
+ Add a link to the instagram page of deepskylog.be

# DeepskyLog 2018.5

+ Issue [#713](https://github.com/DeepskyLog/DeepskyLog/issues/713): Show tweets on the main page of DeepskyLog

# DeepskyLog 2018.4.2

+ Fixed problems when the observer tries to create a pdf report.

# DeepskyLog 2018.4.1

+ Fixed problems with creating pdf files after the update of the php-pdf library.

# DeepskyLog 2018.4

+ Updated all external libraries to make DeepskyLog up to date again.
+ Issue [#674](https://github.com/DeepskyLog/DeepskyLog/issues/674): Problem to import an object list into SkySafari

# DeepskyLog 2018.3.1

Bugfix release.

+ Issue [#705](https://github.com/DeepskyLog/DeepskyLog/issues/705): Problem with uploading observations in .csv format

# DeepskyLog 2018.3

Fixed an ugly bug when adapting a site. It was possible to end up in the middle of the ocean (coordinates 0.0, 0.0) when only the limiting magnitude or the surface brightness was changed.

+ Issue [#694](https://github.com/DeepskyLog/DeepskyLog/issues/694): When updating a location, the longitude and latitude are set to 0.0
+ Issue [#700](https://github.com/DeepskyLog/DeepskyLog/issues/700): Clean up lib/setup/vars.php
+ Issue [#703](https://github.com/DeepskyLog/DeepskyLog/issues/703): Clean up common/content/change_site.php 

# DeepskyLog 2018.2.1

Bugfix release.

+ Issue [#689](https://github.com/DeepskyLog/DeepskyLog/issues/689): Observations in local time without a time end up in the year 0.

# DeepskyLog 2018.2

A lot of changes in the import of OAL files. It should now be possible to add OAL files from SkySafari and DeepskyPlanner, and double observations will no longer be added.
The handling of double observations during CSV import has also improved.

+ Issue [#684](https://github.com/DeepskyLog/DeepskyLog/issues/684): Show the status after the OAL import. 
+ Issue [#683](https://github.com/DeepskyLog/DeepskyLog/issues/683): Adapt instrument: Both focal length and F/D value are needed.
+ Issue [#678](https://github.com/DeepskyLog/DeepskyLog/issues/678): Clean up deepsky/control/add_xml_observations.php #678
+ Issue [#673](https://github.com/DeepskyLog/DeepskyLog/issues/673): Make the OAL import work when oal:observationTargetType is set for the object type.
+ Issue [#672](https://github.com/DeepskyLog/DeepskyLog/issues/672): Problem importing an openAstronomylog file from skySafari
+ Issue [#460](https://github.com/DeepskyLog/DeepskyLog/issues/460): Import observations does not recognise all double observations
+ Issue [#196](https://github.com/DeepskyLog/DeepskyLog/issues/196): Rework the addition of objects during oal import.

# DeepskyLog 2018.1

When the import of a CSV file with observation has problems, not only an error message is given, but the problems are also shown.

# DeepskyLog 5.0.54

Updated external libraries of DeepskyLog.

# DeepskyLog 5.0.53

Bugfix release!

+ Issue [#658](https://github.com/DeepskyLog/DeepskyLog/issues/658): Problem with the DeepskyLog Stars
+ Issue [#653](https://github.com/DeepskyLog/DeepskyLog/issues/653): Code TYP for catabase change CSV file fails --> wrong WIKI
+ Issue [#652](https://github.com/DeepskyLog/DeepskyLog/issues/652): Object Type "Double Star" appears 2 times in menu "selection"
+ Issue [#644](https://github.com/DeepskyLog/DeepskyLog/issues/644): Messier 1 shows "Taki Star atlas" in exponential frequency

# DeepskyLog 5.0.52

In objects details, DeepskyLog now offers a preview in Aladin along with the object information. This preview gives an impression what the object looks like photographically. Of course, it will not look that way visually at the eyepiece. The Aladin preview can be zoomed, panned and maximised. Also, it offers different layers displaying the object taken from different imaging devices.

+ Issue [#660](https://github.com/DeepskyLog/DeepskyLog/issues/660): Show Aladin Light preview in object overview

# DeepskyLog 5.0.51

Fixes some problems found by the deepsky database administrators.

+ Issue [#655](https://github.com/DeepskyLog/DeepskyLog/issues/655): RRO function doesn't seem to work properly
+ Issue [#654](https://github.com/DeepskyLog/DeepskyLog/issues/654): Catalogi drop-down box too small


# DeepskyLog 5.0.50

Object list export now also includes latest observation date, if any. Thus, the user is able to see whether he or she has already observed objects on the list, from within Skysafari.

# DeepskyLog 5.0.49

Along with observations, DeepskyLog now offers exporting object lists to SkySafari. This includes both predefined lists (like the Bambi or BOC lists) and personal observation lists.

+ Issue [#648](https://github.com/DeepskyLog/DeepskyLog/issues/648): Export object lists to SkySafari

# DeepskyLog 5.0.48

DeepskyLog now offers exporting your observations to SkySafari.
The resulting .skylist file can be directly imported into Skysafari and contains your observations marked Observed, along with the date, location, optics used and description.

+ Issue [#646](https://github.com/DeepskyLog/DeepskyLog/issues/646): Create Skysafari list directly from Deepskylog

# DeepskyLog 5.0.47

Corrected the text in the messages you receive when you earned a new DeepskyLog star.

+ Issue [#625](https://github.com/DeepskyLog/DeepskyLog/issues/625)

# DeepskyLog 5.0.46

Updated the external libraries DeepskyLog uses. This will make DeepskyLog more future-proof.

# DeepskyLog 5.0.45

You can now see the number of characters that you already used and can still use in the textareas.

![](https://cloud.githubusercontent.com/assets/7261529/15608906/0b3f5b2c-241d-11e6-8c30-f7fe2faf1741.png)

+ Issue [#618](https://github.com/DeepskyLog/DeepskyLog/issues/618): Text in session has been cut off.

# DeepskyLog 5.0.44

You can now select the Creative Common licenses to add to your sketches and drawings.

![](https://cloud.githubusercontent.com/assets/7261529/15608859/bd456ad8-241c-11e6-923f-58df24193c52.png)
![](https://cloud.githubusercontent.com/assets/7261529/15608861/bd5ef6a6-241c-11e6-8908-1a681a797c13.png)
![](https://cloud.githubusercontent.com/assets/7261529/15608860/bd55437c-241c-11e6-81f1-27874f045562.png)

+ Issue [#597](https://github.com/DeepskyLog/DeepskyLog/issues/597): Offer observers creative commons options when setting a copyright notice.

# DeepskyLog 5.0.43

Fixed some problems with lists.

+ Issue [#606](https://github.com/DeepskyLog/DeepskyLog/issues/606): Missing objects in lists after changing from private to public and adding extra objects

# DeepskyLog 5.0.42

+ Issue [#610](https://github.com/DeepskyLog/DeepskyLog/issues/610): Unclear error message when logging in fails.

# DeepskyLog 5.0.41

+ Issue [#611](https://github.com/DeepskyLog/DeepskyLog/issues/611): Error message after deleting an observation.

# DeepskyLog 5.0.40

+ Reworked the DeepskyLog stars code. Should work much faster and fix some bugs.

# DeepskyLog 5.0.39

+ Issue [#605](https://github.com/DeepskyLog/DeepskyLog/issues/605): Please don't show the dialog after adding an object to an observing list.
+ Issue [#602](https://github.com/DeepskyLog/DeepskyLog/issues/602): Duplicate observations added during CSV import.

# DeepskyLog 5.0.38

+ Issue [#594](https://github.com/DeepskyLog/DeepskyLog/issues/594): Observations of Abell 39 can not be found using the Quick search options

# DeepskyLog 5.0.37

Bug fix.

+ Issue [#590](https://github.com/DeepskyLog/DeepskyLog/issues/590): New object and rename list problems.

# DeepskyLog 5.0.36

The new datatables show an icon when the observation has a drawing.

# DeepskyLog 5.0.35

Bug fix.

+ Issue [#595](https://github.com/DeepskyLog/DeepskyLog/issues/595): Clicking on YD(17/1) 20060721 in the object page of Abell 39 does not return the observations

# DeepskyLog 5.0.34

+ Removed some old libraries. Reworked the popups in DeepskyLog.

# DeepskyLog 5.0.33

+ When seeing a list of the observations, you can know see the diameter of the instruments in mm or in inches.

# DeepskyLog 5.0.32

+ Issue [#297](https://github.com/DeepskyLog/DeepskyLog/issues/297): In the 'Add site' page, we should mention that Limiting Magnitude is Naked Eye Limiting Magnitude.
+ Issue [#565](https://github.com/DeepskyLog/DeepskyLog/issues/565): Unclear / usability: Split entry of catalogue and number
+ Issue [#568](https://github.com/DeepskyLog/DeepskyLog/issues/568): Buttons at Right side: not user-friendly
+ Issue [#572](https://github.com/DeepskyLog/DeepskyLog/issues/572): "Add obs" button gives "new obs list" message when no observation location
+ Issue [#573](https://github.com/DeepskyLog/DeepskyLog/issues/573): NEW button logo incorrectly used for logging new observation
+ Issue [#575](https://github.com/DeepskyLog/DeepskyLog/issues/575): New location: La Silla is "default" google maps location
+ Issue [#580](https://github.com/DeepskyLog/DeepskyLog/issues/580): Some issues with the comets module

# DeepskyLog 5.0.31

+ Issue [#558](https://github.com/DeepskyLog/DeepskyLog/issues/558): Scrolling with "TAB" key does not allow open drop-down menu with arrow key
+ Issue [#559](https://github.com/DeepskyLog/DeepskyLog/issues/559): Error when clicking the number of observations of a catalog or list with overview of observers
+ Issue [#560](https://github.com/DeepskyLog/DeepskyLog/issues/560): Confusing "M45" prefill in Search field
+ Issue [#561](https://github.com/DeepskyLog/DeepskyLog/issues/561): Main "Search observation" button gives Error message
+ Issue [#562](https://github.com/DeepskyLog/DeepskyLog/issues/562): Default language in "search observation query" is DUTCH
+ Issue [#563](https://github.com/DeepskyLog/DeepskyLog/issues/563): Unclear usability: double entry area for search observations
+ Issue [#564](https://github.com/DeepskyLog/DeepskyLog/issues/564): Forgotten translation "stored queries" at botton search query menu
+ Issue [#574](https://github.com/DeepskyLog/DeepskyLog/issues/574): URL to "new location" in personal settings does not work

# DeepskyLog 5.0.30

+ Fix the layout of the catalogs page. See issues [#425](https://github.com/DeepskyLog/DeepskyLog/issues/425) and [#523](https://github.com/DeepskyLog/DeepskyLog/issues/523).

![catalogs](https://cloud.githubusercontent.com/assets/7261529/12338717/5aab37b4-bb11-11e5-946c-9dc469484de4.png)

+ Also add the 'Register' button at the end of the registration page. See issue [#441](https://github.com/DeepskyLog/DeepskyLog/issues/441).

# DeepskyLog 5.0.29

+ Major speed improvement in the 'Popular Observers' page. Some pages which are only visible for administrators are also much faster now. See issue [#549](https://github.com/DeepskyLog/DeepskyLog/issues/549).

# DeepskyLog 5.0.28

+ Adapt drop-down menu's to make it possible to enter text. See issue [#546](https://github.com/DeepskyLog/DeepskyLog/issues/546).

![dropdown](https://cloud.githubusercontent.com/assets/7261529/12310713/1087c568-ba52-11e5-94f0-5293c6bc2e58.png)

# DeepskyLog 5.0.27

+ Added new statistics. You can now see the number of observations per country and the number of observations per month. Not only for yourself, but also for the whole DeepskyLog database or for a given country. The loading of the statistics page is loading much faster now. See issue [#544](https://github.com/DeepskyLog/DeepskyLog/issues/544).

![chart](https://cloud.githubusercontent.com/assets/7261529/12256271/5dba0b18-b8fc-11e5-95f9-55ebfbf5feb1.png)
![chart 1](https://cloud.githubusercontent.com/assets/7261529/12256273/6023dd48-b8fc-11e5-9d63-b575df759621.png)

# DeepskyLog 5.0.26

+ The administrators can again adapt the firstname, name and mail address of observers. See issue [#524](https://github.com/DeepskyLog/DeepskyLog/issues/524).

# DeepskyLog 5.0.25

+ When searching for an object, you DeepskyLog tells you if you have already observed that object using a code: Y(318/7), means that you have already observed this object 7 times, and there are already 318 observations of this object in total. When you click the code, you are now correctly taken to the list of your observations. See issue [#533](https://github.com/DeepskyLog/DeepskyLog/issues/533).

# DeepskyLog 5.0.24

+ DeepskyLog adds the possibility to reset your password. See issue [#367](https://github.com/DeepskyLog/DeepskyLog/issues/367).
![lostpassword1](https://cloud.githubusercontent.com/assets/7261529/11906557/ba7bcb26-a5cd-11e5-9303-62770bb87440.png)
![lostpassword2](https://cloud.githubusercontent.com/assets/7261529/11906555/ba74fab2-a5cd-11e5-9c9c-d18e06d03c7d.png)
![lostpassword3](https://cloud.githubusercontent.com/assets/7261529/11906556/ba7875de-a5cd-11e5-8fa1-45a320639157.png)

# DeepskyLog 5.0.23

+ DeepskyLog sends more professional looking mails. See issue [#530](https://github.com/DeepskyLog/DeepskyLog/issues/530).
![issue530](https://cloud.githubusercontent.com/assets/7261529/11608070/c3beafe6-9b5f-11e5-8cab-14b5f8cf12c6.png)

# DeepskyLog 5.0.22

+ The new datatables don't show the instrument name anymore, but only the diameter. See issue [#525](https://github.com/DeepskyLog/DeepskyLog/issues/525)

# DeepskyLog 5.0.21

+ Readded the translate button to the new datatables. See issue [#515](https://github.com/DeepskyLog/DeepskyLog/issues/515)
![issue515](https://cloud.githubusercontent.com/assets/7261529/10967580/c293c8ec-83bb-11e5-8a70-c5f70b162736.png)

# DeepskyLog 5.0.20

+ Reworked the settings page. It is not longer needed to enter your password when you change some settings. Resetting your password is also more user friendly.

![newsettings](https://cloud.githubusercontent.com/assets/7261529/10791137/56efcc4c-7d87-11e5-9f6d-26e794ec77e9.png)

![changepassword](https://cloud.githubusercontent.com/assets/7261529/10791153/72c4b180-7d87-11e5-895d-9eb66628c323.png)

See issue [#497](https://github.com/DeepskyLog/DeepskyLog/issues/497), issue [#508](https://github.com/DeepskyLog/DeepskyLog/issues/508), issue [#509](https://github.com/DeepskyLog/DeepskyLog/issues/509), issue [#444](https://github.com/DeepskyLog/DeepskyLog/issues/444) and issue [#449](https://github.com/DeepskyLog/DeepskyLog/issues/449).

# DeepskyLog 5.0.19

+ Speed up the table with the observations. This change is at this moment only visible if you search for observations using the menu at the left of your screen. Expect this change everywhere in one of the next releases.

![datatables](https://cloud.githubusercontent.com/assets/7261529/10756130/5b1320de-7ca2-11e5-9f73-72947bdbf548.png)

# DeepskyLog 5.0.18

+ Add the search field to the 'Adapt location' screen.

See issue [#503](https://github.com/DeepskyLog/DeepskyLog/issues/503)

# DeepskyLog 5.0.17

+ Make it possible to remove or adapt comet observations.

See issue [#501](https://github.com/DeepskyLog/DeepskyLog/issues/501)

# DeepskyLog 5.0.16

+ Make adding comet observations work again.

See issue [#499](https://github.com/DeepskyLog/DeepskyLog/issues/499)

# DeepskyLog 5.0.15

+ Sort on the diameter of the instruments, not longer on the name of the instrument.
+ Remove query to search for all observations made with a certain instrument.

See issue [#481](https://github.com/DeepskyLog/DeepskyLog/issues/481) and issue [#417](https://github.com/DeepskyLog/DeepskyLog/issues/417)

# DeepskyLog 5.0.14

+ Fixed problem with dates when adapting a session
+ Return to list of personal sessions after adding, adapting or deleting a session.
+ Fix moon size in the left menu.

See issue [#486](https://github.com/DeepskyLog/DeepskyLog/issues/486)

# DeepskyLog 5.0.13

+ Fixed errors in the comets module when not logged in. Make it possible again to add new comets to DeepskyLog.

See issue [#493](https://github.com/DeepskyLog/DeepskyLog/issues/493)

# DeepskyLog 5.0.12

+ Reworked the table for the 'Most popular objects'. The table should load much faster and already shows the new style that will be implemented for all tables.

![The new tables](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/issue422.png)

See issue [#422](https://github.com/DeepskyLog/DeepskyLog/issues/422)

# DeepskyLog 5.0.11

+ When showing a list of objects, the columns with 'Highest altitude', ... were not always calculated.

See issue [#482](https://github.com/DeepskyLog/DeepskyLog/issues/482).

# DeepskyLog 5.0.10

+ You can now download forms to make sketches and log your observations. Go to the menu 'Downloads'-'Forms'.

![Sketch form](https://cloud.githubusercontent.com/assets/1202239/9698630/e2f8ce24-53bf-11e5-9949-f245895f4585.png)

See issue [#402](https://github.com/DeepskyLog/DeepskyLog/issues/402).

# DeepskyLog 5.0.9

+ The footer is always shown now.

See issue [#483](https://github.com/DeepskyLog/DeepskyLog/issues/483).

# DeepskyLog 5.0.8

+ Make it possible for observers which are not logged in to change the date.
+ Make it possible for observers which are not logged in to use observing lists.

See issue [#376](https://github.com/DeepskyLog/DeepskyLog/issues/376).

# DeepskyLog 5.0.7

+ Made the sidebar cleaner.
+ Fix the sidebar. When scrolling down, the sidebar will no longer move out of the page.
+ Only show the logo the first time an observer visits the home page after a new version of DeepskyLog is available.
+ Add a link to the What's new page when clicking on the DeepskyLog logo.
+ Add tooltips to the icons.

See issues [#303](https://github.com/DeepskyLog/DeepskyLog/issues/303), [#304](https://github.com/DeepskyLog/DeepskyLog/issues/304), [#355](https://github.com/DeepskyLog/DeepskyLog/issues/355) and [#446](https://github.com/DeepskyLog/DeepskyLog/issues/446).

# DeepskyLog 5.0.6

+ Added link to the What's New page.
+ Move all documentation to GitHub.

See issue [#471](https://github.com/DeepskyLog/DeepskyLog/issues/471).

# DeepskyLog 5.0.5

Version 5.0.5 makes sorting on 'Max altitude' and 'Highest altitude' work again. See issue [#451](https://github.com/DeepskyLog/DeepskyLog/issues/451).

# DeepskyLog 5.0.4

Version 5.0.4 fixes some issues when using DeepskyLog on iPads. See issue [#442](https://github.com/DeepskyLog/DeepskyLog/issues/442).

# DeepskyLog 5.0.3

+ Page number didn't reset when changing lists. This is fixed now. See issue [#454](https://github.com/DeepskyLog/DeepskyLog/issues/454).

# DeepskyLog 5.0.2

DeepskyLog 5.0.2 will calculate the magnification automatically when entering a new observation. You only need to select your telescope, eyepiece and (eventually) lens. See issue [#407](https://github.com/DeepskyLog/DeepskyLog/issues/407).

# DeepskyLog 5.0.1
+ This version fixes makes sure the correct css file is loaded the first time you visit DeepskyLog 5.0. The strange blue background of DeepskyLog should not be seen again. See issue [#443](https://github.com/DeepskyLog/DeepskyLog/issues/443).

# What's new in DeepskyLog 5.0?

DeepskyLog 5.0 was released August 28, 2015. Focus in DeepskyLog 5.0 was on the new layout. However, a lot of new functionalities were also added.

## A brand new look

DeepskyLog has a brand new look, based on the latest web technologies. This should make sure that DeepskyLog works much better on smaller devices, such as tablets and mobile phones.

![New DeepskyLog 5.0 look](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/NewLook.png)

## Improved layout to see observations

DeepskyLog also improves the way a list of observations is displayed. The interesting functions are now accessible using buttons (in stead of normal links).

![Improved layout to see observations](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/observations.png)

## New table sorter

New possibilities to sort and search the (many) tables of DeepskyLog:
+ Easy to sort the tables using the arrows above the columns.
+ Easy to search the table using the white field on top of the columns.
+ Possible to sort on multiple columns at the same time. You can do this by pressing the shift-button while clicking the arrows of a second (or third, ...) column.
+ Possible to move columns using drag&drop.
+ Less columns are shown at a first glance. You can still see all information by clicking the 'Show columns' button.

These changes will be seen on almost all DeepskyLog columns.

![The new tablesorter options](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/tableSorter.png)

## Mobile devices

DeepskyLog 5.0 will finally be usable on mobile devices such as smartphones and tablets. The user interface will adapt automatically when a smaller screen is used.

![The mobile version of DeepskyLog](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/mobile.png)

## Reworked 'My locations' page.

DeepskyLog 5.0 changes the way you work with observing sites.

+ The actual weather predictions (using ClearOutside) are shown for your observing sites.

![Weather conditions for your observing sites](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/location1.png)

+ Adding an observing site does not longer happen manually, but is done interactively using Google Maps. Just search for a location and drag and drop to finetune the spot. On the map, you will see all your personal observing sites.

![Using google maps to add locations](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/location2.png)

## Awards

DeepskyLog 5.0 adds awards, implemented as DeepskyLog stars. Collect DeepskyLog stars by logging observations of the Messier, Herschel-400, Herschel-II objects and by drawing them!

![The new DeepskyLog awards](https://github.com/DeepskyLog/Documents/blob/master/Images/Release%20Notes/5.0/DeepskyLogStars.png)

# What's new in DeepskyLog 4.3

DeepskyLog 4.3 was released on January 19, 2012.

## HTML 5

DeepskyLog 4.3 uses HTML 5. At this moment, this change is minor for the users, but in later versions, more and more HTML 5 features will be used.
However, some small changes are already visible in DeepskyLog 4.3. The pictures show how the new quick pick bar looks like (look for the cross to erase the search field!) and how nice error messages are displayed when a wrong value is entered in one of the forms. These changes are only visible in a recent, modern browser.
Expect more changes showing the power of HTML 5 in DeepskyLog 4.4 and later!

![](http://www.distant-targets.be/files/DSL/images/dsl43-1.png)

![](http://www.distant-targets.be/files/DSL/images/dsl43-2.jpg)

## Google translate integration

Are you interested in the descriptions of observers who logged their observations in a language you don't understand? Google translate is integrated in DeepskyLog 4.3 to help you.
When you see a description of an observation which is not in your language, a 'Translate'-button appears. Clicking this button, translates this observation. This translation will not be perfect, but most of the time, it will be good enough to understand.
Thanks to this feature, native English (or French, German, even Icelandic) speakers can understand the 43000 observation which have a description in Dutch.

![](http://www.distant-targets.be/files/DSL/images/dsl43-3.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-4.jpg)

## OpenAstronomyLog 2.1 compatibility

DeepskyLog 4.3 is fully compatible with openAstronomyLog 2.1 (OAL 2.1). This makes it possible to exchange observations between different applications (Eye&Telescope, Observation Manager and DeepskyLog).
OAL 2.1 makes it possible to add pictures to the sessions. This can be a picture of the place where you observed, your observing buddies or an image of the night sky at the session location.

![](http://www.distant-targets.be/files/DSL/images/dsl43-5.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-6.jpg)

## Nicer way to display images

Whenever you click on an image in DeepskyLog, DeepskyLog shows the image in a nice frame.

![](http://www.distant-targets.be/files/DSL/images/dsl43-7.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-8.jpg)

## Double stars

We worked on the object database for DeepskyLog 4.3. We included double stars from the constellations Auriga, Cepheus, Cetus, Eridanus, Gemini, Canis Minor and Orion. More constellations will follow soon! We also checked the coordinates of all Abell planetary nebulae.
In fact, we are always working on the object database! You don't have to wait for a new release to enjoy the database changes.

## Image catalogs

DeepskyLog is a very powerful tool, where you can create personalized atlasses and image catalogs.
However, making your own image catalog is time consuming. To help you, we created some interesting image catalogs and made them available for download. They are very useful for telescopes with a goto system, where the goto system guides you to the neighbourhood of the object. Using the images, it is very easy to find the final object.
In DeepskyLog 4.3, we ship an image catalog for the Abell planetary nebulae and catalogs with all deepsky objects of the constellations which are visible from mid-northern latitudes.

![](http://www.distant-targets.be/files/DSL/images/dsl43-9.jpg)

## Observer statistics

In DeepskyLog 4.3, you can see interesting graphs showing the number of observations someone did over the years and showing the number of objects of a certain type observed.

![](http://www.distant-targets.be/files/DSL/images/dsl43-10.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-11.jpg)

## Generate your own deep-sky atlas!

DeepskyLog has an option to create your own deep-sky atlas!
The overview atlas has pages of 20 degrees, and shows stars to magnitude 8, the lookup atlas has pages of 10 degrees, and shows stars to magnitude 11 and the detail atlas has pages of 5 degrees, and shows stars to magnitude 14.
The atlases are personalized, showing which objects you have already seen and drawn and showing which objects someone else in DeepskyLog has already seen.

![](http://www.distant-targets.be/files/DSL/images/dsl43-12.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-13.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-14.jpg)

## New menu bar

DeepskyLog 4.3 has a new menu bar, just like a desktop application. This menu bar makes sure that there is more space for the menu with the observing lists when you are logged in. This menu also make DeepskyLog easier to use with small resolution computers.

![](http://www.distant-targets.be/files/DSL/images/dsl43-15.jpg)
![](http://www.distant-targets.be/files/DSL/images/dsl43-16.jpg)
