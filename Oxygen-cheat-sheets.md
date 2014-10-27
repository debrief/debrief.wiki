We haven't been able to get our cheat sheets to transform to pdf in our automated build.

But, we have got it working in Oxygen.  Here are John's steps to do the transform in PDF:


* take copy of the debrief.info.zip file, from org.mwc.debrief.help/cheat_sheets
* find the Oxygen installation folder
* unzip the zip file into oxygen/frameworks/dita/DITA-OT/plugins (so we see info.debrief in that folder)
* cd to the DITA-OT directory and type ````ant -f integrator.xml````
* open Oxygen, navigate to the map.ditamap file that is in the org.mwc.debrief.help/cheat_sheets/dita 
* open the file in Oxygen
* open the "configure transformation scnenarios" dialog box in Oxygen
* take a duplicate of the ````DITA Map PDF```` scenario
* edit the scenario by adding a new Parameter: ````transtype```` with value of ````debrief````

You can then run the job, and the PDF will open. The PDF

## Formatting tricks to support print or screen

* **Just print** - put the text into an ````<i>just print here<i>````
* **Just screen** - surround the text with ````<i>NoPrint</i>just screen text here<i>NoPrint</i>````