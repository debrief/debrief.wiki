**Note:** the content of this page has largely been superceded by the new [On-boarding](On-boarding) page.

## Setup your environment

* You'll need an 3.8.2 version of Eclipse IDE for Java EE Developers. Download and install it
* Open Eclipse
* Create a suitable workspace
* You now need to install E-Git. Go to Help/Install New Software, search for "git". There will be a long pause, then you'll be able to download it.
* If you're running Juno (3.8) then you'll also need to download/install the Graphical Editing Framework (GEF) SDK, in order to get the Draw2d libraries necessary for the ASSET vessel monitor. You will also have to install the "Eclipse XML Editors and Tools" feature, to get XML schema support.
    You may have to restart Eclipse, that's ok.

## Get Debrief

* Now select File/Import and find Git/Projects from Git
* If you've been given your own repository, please use that. If not, here's a read-only URL for the master: https://github.com/debrief/debrief
* Now clone the repository to your machine
* 'master' is the working branch to clone
* The clone will take a while, there are probably a couple of hundred Meg in there
*  Once the clone is complete,  navigate down into the root folder tree, then select "Import Existing Projects"

## Do first build

* You may need to set your workspace setup and compiler settings to Java 1.7
* It's worth starting with a Project/Clean... 
* The project stores a pair of settings files for Eclipse Code Formatter and Eclipse Cleanup Preferences, these are in the top level contribs folder.  It would be wise to go into Eclipse preferences and import these two files. This will prevent unnecessary code modification caused by different curly brace settings.
* Now open debriefng.product from org.mwc.debrief.core
* From the bottom-left of the product pane select "Launch an Eclipse application"
* If the app fails to load, select Run/Run Configurations, navigate to "Plug-ins" tab, and click on "Add required plugins".
* Then Apply/Run  (this fix only needs to be run once)

## Run through the tutorial

Note: normal Debrief users start the tutorial from an installed copy of Debrief.  As a developer, you'll probably be working with a copy of Debrief direct from the Eclipse IDE.  So, you won't have the 'sample-data' folder in your installation root.  The sample data is contained in the source-set at:
/trunk/org.mwc.cmap.combined.feature/root_installs/sample_data 

* Debrief has an in-built self-teach tutorial
* On first opening, the app should show the welcome view.  If it doesn't, select Welcome from the Help menu
* From the Welcome view, select the "Tutorials" page
* Now scroll down the page and select "A Debrief walkthrough" under "Finding your sea legs in Debrief NG". 
* Now work through the cheat-sheets.  On completion it's probably worth you doing the "Using Debrief in analysis" cheat-sheet from the same page.

Once the cheat-sheets are complete, you're a qualified Debrief user ;-)  You're now ready to become a Debrief developer.

## [Building Debrief Lite](#building_d_lite)

* Go into `org.mwc.debrief.lite`
* Run `ant clean dist`

##   [Performing a release](#performing_a_release)
* Install Apache Maven version 3.0.x ( from http://maven.apache.org/download.cgi). Currently (Oct 2013),  Maven 3.1 doesn't work because of bughttps://bugs.eclipse.org/bugs/show_bug.cgi?id=406056.
* Install Ant 1.9.4 (Ant 1.9.3 will not handle the DITA transform for the cheat sheets)
* Note for Ian: until Maven 3.1 works, use this command line call:  `~/Downloads/apache-maven-3.0.5/bin/mvn clean verify -DskipTests`
* clone Debrief git repository
* call:  `mvn clean verify` or `mvn clean verify -DskipTests`

It will create update site in org.mwc.site/target and RCP applications for Linux 32-bit and 64 bit, Windows 32-bit and 64 bit, and Mac Cacao 64-bit in org.mwc.product/target/products.

* You can also try: `mvn clean verify -fae`

It will run tests, and, no matter if they fails, continue to build update site, RCP apps.

Note: When you update version of some plugin you also have to update version in pom.xml or call (before committing):

`mvn org.eclipse.tycho:tycho-versions-plugin:update-pom`

Running the test suite
You need only to call:

`mvn clean verify`

or

`mvn clean verify -fae`

Note: Unit tests are spread sporadically across the sources.  To run it, right-click on the org.mwc.debrief.test project in the Package Explorer/Project Explorer view and select Run As>JUnit Test and /or right-click on the org.mwc.debrief.test2 project and select Run As>JUnit Plugin Test.

## Formal Release

Making a formal build consists of these steps:

* find the Git update that represents the last formal build (when the versions were updated)
* select that, then ctrl-shift the newest trunk release
* SourceTree will show the deltas over that period
* for each Plugin in the listing, increment the META-INF version number
* also update the combined.feature files if any of their plugins were updated
* if cheat-sheets have changed, use Oxygen to generate a new Tutorial.pdf. You will have to move it from cheat_sheets/dita/out into combined.feature/root_installs.  Alternatively, run the **cheat_transform.xml** Ant task in org.mwc.debrief.help. This build step hasn't been included in the Travis build yet, because we've struggled to create the correct Travis hosting environment so far.
* if the user guide has substantially changed, regenerate the online help. Open the "Transformation Scenarios" dialog in Oxygen, then right-click on an entry in the top-list and select "Import scenarios".  The **Debrief Webhelp" scenario will be imported. Run it, then ftp the results to the website.
* update the product version in org.mwc.product
* update the about.mappings in org.mwc.debrief.core
* run the Maven test suite  (mvn clean verify)
* run the Maven update POM task
* run the Maven build task
* once the release branch is merged into Master, create a git tag on the master branch: Stable_20140430_3.0.290
* produce a new release on github:
    * from the releases page, click on *Draft a new release*
    * put the date & version number in as the version
    * go through the commits since the last stable release, listing the changes
    * download Win32 version & burn the build to a CD for main customers, include the date and version number on the CD

## Maven Tasks as Eclipse external task

### Maven update versions
* Location:    `/Volumes/Sys_Slow/NoBackup/Downloads/apache-maven-3.0.5/bin/mvn`
* Working Directory:  `/Users/ian/git/deb_38_trial`
* Arguments:   `org.eclipse.tycho:tycho-versions-plugin:update-pom`

### Maven build
* Location:   ` /Volumes/Sys_Slow/NoBackup/Downloads/apache-maven-3.0.5/bin/mvn`
* Working Directory: ` /Users/ian/git/deb_38_trial/`
* Arguments:  ` clean verify -DskipTests`

### Maven collate documents
* Location:   ` /Volumes/Sys_Slow/NoBackup/Downloads/apache-maven-3.0.5/bin/mvn`
* Working Directory: ` /Users/ian/git/deb_38_trial/org.mwc.debrief.help`
* Arguments:  ` clean verify -DskipTests`

## Building debrief-lite
Debrief-Lite is built as part of the maven build script. Alternatively, it can be built using this ant command:

`ant -f build-debrief-lite.xml` 

**Note:** if Debrief-Lite fails to start using IDE on MACOS, use the flag setting recorded in this issue: https://github.com/debrief/debrief/issues/2997

The compiled single-file .jar file will be found in `org.mwc.debrief.legacy\dist`.

## License Header

The following header will be included at the top of each Java file created for the Debrief project.  We won't insert this into any Third Party sources included in the project:

````
/*
 *    Debrief - the Open Source Maritime Analysis Application
 *    http://debrief.info
 *
 *    (C) 2000-2016, Deep Blue C Technology Ltd
 *
 *    This library is free software; you can redistribute it and/or
 *    modify it under the terms of the Eclipse Public License v1.0
 *    (http://www.eclipse.org/legal/epl-v10.html)
 *
 *    This library is distributed in the hope that it will be useful,
 *    but WITHOUT ANY WARRANTY; without even the implied warranty of
 *    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
 */
````