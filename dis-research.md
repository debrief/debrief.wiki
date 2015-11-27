## DIS Shared Understanding
Here's a fairly broad document covering DIS.  I suggest it can used as a shared reference, and as an "anchor" to support comment-based discussions:
* Copy of [DIS Plain & Simple](https://docs.google.com/document/d/1iR8IiQgEydA4vZJMxuZqrjPTvAzmINfxyL8qy3mASr8/edit?usp=sharing) - anyone can comment, please provide initials


## DIS references
* [DIS Reference Page](https://cs.gmu.edu/~white/Pages/dis.html)
* [*enumerations and bit encoded fields* (zip file)](http://www.sisostds.org/DigitalLibrary.aspx?Command=Core_Download&EntryId=41145)
* [Wiki page](https://en.wikipedia.org/wiki/Distributed_Interactive_Simulation)
* [DIS Glossary & Overview (.doc)](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&ved=0CF0QFjAHahUKEwiq9uuCjpjJAhVDvRQKHV5lBeo&url=https%3A%2F%2Fwww.sisostds.org%2FDigitalLibrary.aspx%3FCommand%3DCore_Download%26EntryId%3D29302&usg=AFQjCNHbhiBCVmEDrTaWZBD2tFUWKg4yVw&sig2=Sbtx7u2FyLv-fhZOSy8OGg&bvm=bv.107467506,d.d24&cad=rja)
* [links to assorted articles](http://faculty.nps.edu/brutzman/vrtp/dis-java-vrml/AnnotatedReferences.html)
* [Interesting AUS article on which PDUs to support](http://dspace.dsto.defence.gov.au/dspace/bitstream/1947/4071/1/DSTO-TR-1565%20PR.pdf)
* DIS [JavaDoc](http://open-dis.sourceforge.net/javadoc/open-dis/docs/index.html)
* DIS [Enumerations](http://open-dis.sourceforge.net/javadoc/disenum/docs/index.html)
* OpenDIS [Research Paper](http://open-dis.sourceforge.net/Propaganda_files/SisoDISPaper.pdf)
* OpenDIS [ppt presentation](http://open-dis.sourceforge.net/Propaganda_files/Open-DIS.ppt)
* Interesting article on [strategies for subscription types](http://wiki.flightgear.org/Distributed_Interactive_Simulation#Protocol:_Message_Types)

## DIS libraries
* [OpenDIS](http://sourceforge.net/projects/open-dis/)

### JS
* [JavaScript client](https://www.movesinstitute.org/2013/11/25/native-dis-in-javascript/)

## DIS messaging plan

### Requirements
* View live version of Odin simulation
* Pause/terminate/restart Odin simulation
* Browse available simulations (nice to have)
* Edit Odin scenario file (nice to have)
* Start Odin simulation running (nice to have)

### Simulation entity objects / messages
The messages from Odin are to be reflected in Debrief as follows:
* **Dynamics** - vessel state messages (lat/long/course/speed)
* **Tactics changes** - decisions made by participants, represented as time-stamped narrative messages
* **Detections and track updates** - sonar detections (lines), plus target tracks (represented as a new object - a Sensor Track object that is a child of the parent sensor)
* **Launches** (e.g. countermeasure and weapon) - creation of new tracks on the plot
* **Communication messages** - represented as time-stamped narrative entries
* **Detonations** - time-stamped lat/long marker shown on the plot
* **Destructions/platform deletions** - removal of tracks from the plot

### Simulation control messages

## Questions
* DIS standard mandates use of DR algorithm.  Entity updates only sent when entity position goes outside DR threshold (to minimise bandwidth)