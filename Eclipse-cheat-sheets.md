## Cheat sheets in Debrief
Debrief uses cheat sheets as a means of users being able to self-teach with the application.  This mechanism suits users that work at a machine without an Internet connection, or a machine without speakers.  The cheat sheets are also integrated with Debrief, so that if a user has a working copy of Debrief, then he/she can teach himself what to do (which is suited for an analyst being metaphorically parachuted into an exercise at sea, without the opportunity for direct support).

The same set of content is delivered in two mediums: 

* as computer-based training within the application (cheat sheets)
* as a PDF document that may be printed off (tutorial)

But, some content is specific to each separate medium:  computer-based guidance can refer to help-links alongside the guidance, whereas printed guidance must refer to other printed reference materials.  See [Custom markup](#custom-markup) for more details

## Introductory articles
This series of articles give an introduction to the concept of Eclipse cheat sheets:

* [Using cheat sheets](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-cheatsheets.htm)
* [Creating simple cheat sheets](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fua_cheatsheet_simple.htm)
* [Creating composite cheat sheets](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fua_cheatsheet_composite.htm)
* [Cheat sheet authoring guidelines](http://help.eclipse.org/indigo/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/ua_cheatsheet.htm)
* [Cheat sheet schema](http://help.eclipse.org/indigo/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/ua_cheatsheet.htm)

A separate pair of schemas, for cheat sheets and composite cheat sheets are present in the repo in [this](https://github.com/debrief/debrief/tree/master/org.mwc.debrief.help/cheat_sheets) folder, though they aren't official.

## Custom markup

When delivered from within Debrief, the cheat sheets do not render text marked with HTML italic (````<i>````) markers.  So, we use two different strategies to support our different outputs.

### Content for online only
Use a pair of ````<i>NoPrint</i>```` snippets to *book-end* the bounds of the content that is only to be delivered in online training: 
````
<i>NoPrint</i>
(click on the Help icon above)
<i>NoPrint</i>
````
### Content for print only
Denote text for print only within a standard ````<i>I am for print only</i>```` italics markup block:
````
<i>Read the <b>Time Control</b> section of the Debrief User Guide</i>
````

## Reviewing online version of cheat sheets

See [here](review-cheat-sheets-in-eclipse) for how to review the cheat sheets from within Eclipse.
## Transforming printed cheat sheets

Nothing needs to be done to prepare the cheat sheets for being run from within Debrief.  The pdf printable versions need to be run through a transform.  The transform converts them first to DITA, then to PDF.

This transform has been automated from within a Maven build task.  The build task is loosely described in the [Maven Collate documents](Getting-started-in-Debrief-development#maven-collate-documents) part of the **Getting started in Debrief development** wiki page.

**Note:** the Maven build is only really reliable under Linux/OSX. But, it's possible to create the cheat sheets from Oxygen using [these steps](Oxygen-cheat-sheets)

## Obtaining an editable set of cheat sheets

For the software developer, it's convenient that the user documentation is in the software repo - so that its possible to submit changed software plus the changed guidance that relate to that software.

For the technical author, this is a pain - since it involves downloading a much larger repo.

Sorry.

Anyway, here are the steps:

1. Register with GitHub
2. Download a GitHub client for your PC (SourceTree is a great free app for PC & Mac). GitHub also provides it's own client (also free for PC & Mac).  
3. Login to GitHub, navigate to the Debrief repo (https://github.com/debrief/debrief), and click on **Fork**. This will create your own copy of the Debrief repo.
4. Open your GitHub client, and clone your copy of Debrief to your own machine.
5. Use your GitHub client to create a *Branch* in your repo copy
6. Work on your own copy of the sources (guidance is in *org.mwc.debrief.help/cheat_sheets*)
7. Use your GitHub client to commit your changes
8. Use your GitHub client, or navigate to your cloned Debrief repo page, and "Create a Pull Request".
9. From your GitHub repo site, using your web browser, detail the changes in this Pull Request - then "Confirm Pull Request"
10. Wait for the Pull Request to be *merged* into the master.