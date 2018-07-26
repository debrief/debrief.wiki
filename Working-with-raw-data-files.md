This is a mini-tutorial, aimed at helping new Debrief users to work with the raw data used by Debrief.

Debrief has two main file formats.  The `.rep` format, and `.dpf` format.  These are both instances of existing file formats, with the unique file suffixes used to help organise data.

## Replay Format
Back in the mid-90s, when Debrief was started, we looked around for an existing standard file format for exchanging track data.  There was a legacy application called _Replay_ that read and displayed track data - so we adopted that standard for storing/exchanging track data.  What happened to _Replay_? That's a mystery.

The Replay file format (.rep) included a comment marker, `;`.  As we needed to store other data types (such as sonar bearings) we introduced these new formats, each starting with a `;` character - this would mean that, if necessary they could still be read by the legacy Replay app.

Have a look inside a .rep file. Right-click on `boat1.rep`, and select `Open With` ... `Text editor`.  It's just a whitespace delimited text file. Again open shapes.rep file with Text editor. It has has included so many comment markers,`;` at the starting of each lines. 

Here is a reference for the Replay File Format, now's a good time to read some of it:
http://www.debrief.info/tutorial/#reference.html#replay_file_format

You'll see there are lots and lots of different types of annotations in there, many more than can be generated using the menus/commands in Debrief itself.  This is because a lot of the data only arrives from external recording systems, in high volumes - so it's more likely that organisations will produce a `.rep` translator than would expect users to type them all in.  Conversely, there isn't a `.rep` format for something like a `Scale` control.  That's because there will only be one, and it's quicker for a user to click on the menu options than to enter it into the `.rep` file.

## Debrief Plot Files
As Debrief grew, analysts were adding increasing amounts of information to the plot, and applying formatting to the data on the plot.  It wasn't possible to store all this data in the `.rep` file format, so Debrief adopted a structured data format - `XML`.  XML is a very versatile storage format, that optionally supports _Schema_ files that specify how the data is structured.

This proved a useful way of storing complex Debrief plots.  Since XML files are quite commonly used, and lots can be found on common PCs, the `.pdf` file suffix (Debrief Plot File) was chosen instead - as a way of identifying Debrief's XML files.

You can have a look inside a .dpf file.  Find `sample.dpf`, right-click on it, and select `Open With`...`XML Editor`.  This editor has two modes (indicated by the tabs at the bottom of the page). `Design` mode shows a structured tree-like editor. If you expand `session`, then `layers`, then `track` you'll see how a track is stored - with lots and lots of metadata inside it.  The series of positions are stored in `TrackSegment`.  Alternatively switch to the `Source` view, and see the raw XML data.  Yes, there's lots, and lots, and lots of it. 

## Playing with .rep files, 1 - rectangle
At the very start of the Debrief tutorial you will have worked with a .rep file: `boat1.rep`.  We're going to work with that now.

In the Debrief _Navigator_ view, find `boat1.rep`, and make a copy of it - naming it something like `tutorial.rep`. Now right-click on that file, and select `Open with` ... `Text editor`.   Delete all the rows, except the first 20 or so (so you'll include the line beginning `951212 052000.000`).  Now, save that file, right-click on it, and select `Open with` ... `Debrief Plot Editor`.

You should see a short period of data for the _Nelson_ track, maybe including a color change.

Now look back at the text editor view. As the reference guide indicated, there's a two-character code that specifies how the positions are formatted `@C` indicates a `Red` vehicle of `Unknown` type.  Have a go at changing a `@C` to `@G`, then reload in the `Debrief Plot Editor`. You'll see a segment on the line has changed color.

Next we're going to draw a bounding box around this track section.  Scroll down the reference guide until you find the `;RECT` format. Accompanying it will be a comment explaining the fields.  Copy both lines, and paste them into the bottom of your `tutorial.rep` file.  **Note:** - you don't _need_ the comment to be copied over, it will just be ignored by Debrief anyway). It's just a convenient way for new users to have te reference information next to where you're trying to type in the fields.

The comment explains that it's expecting top-left (TL) and bottom-right (BR) coordinates for the corners of the rectangle. If we look at the shape of our track segment, it goes from top-right to bottom-left.  So, we've got our corner coordinates, it's just that they're a bit mixed up.  

So, we can copy the elements of the first and last track line to populate the fields in the rectangle.  So, we take the Latitude from the first position (_top_ - `22 11 10.63 N`) and put it into the first coordinate of the rectangle, and the Longitude from the last position (_right_ `21 46  1.22 W `).   So, that's the top-left.  Next take the latitude from the last position (_bottom_ - `22 10 35.04 N`) and the longitude from the first position (_right_ - `21 41 52.37 W`) and put them into the bottom-right of the rectangle.

You should have something like this:
````
;RECT: @@ 22 11 10.63 N 21 46  1.22 W 22 10 35.04 N 21 41 52.37 W XX..XX
;; symb, tl corner lat & long, br corner lat & long, label
````

Hold on, hold on.  Don't load the changed `tutorial.rep` yet - you'll panic.  The styling (Symbology) that's in the default format above specifies `@` as the color (that's **white**).  If you load that, you won't see it against the white background.  So, change the symbology code to give a green rectangle.

Once that's done - you can load the file in the `Debrief Plot Editor`, and you should see your rectangle. In Debrief's `Outline` view you'll see that the shape has been automatically loaded into an `Annotations` folder.  Oh, and you'll see the rectangle is named according to those characters at the end of the rectangle.  

Now would be a good time to change that text label to `Area of coverage`, and re-load.

Can't see the label once it's loaded?  You will if you zoom out. The default location for the label is on the left, so it was just off the visible screen.  If you right-click on the rectangle in the `Outline view` you can change the `Label Location` to `Top` - and it will appear at the top.
 
## Playing with .rep files, 2 - time text
Ok, that's latitudes and longitudes. Let's play with time.  We want a text label to appear when we're about 1/2 way through the vessel track, in the centre of the rectangle.

You'll need to use `;TIMETEXT` for this.  So, copy the line (and it's comment) over from the reference document into your `tutorial.rep` file.

````
;TIMETEXT: @@ YYMMDD HHMMSS DD MM SS.S H DDD MM SS.S H XX..XX 
;; symb, date, lat & long, text 
````

Ok. we're going to have to put the 1/2 way time into that date-time. Box the date is the same for the whole data file, so you can copy in `951212` (12th December 1995). For the time we want it to be 1/2 way through the time.  I estimate that will be at around 10 minutes past 5 - so it's `051000.000`. Use that as the time.  For the location, we'll need the Southern edge of the data area - that will be the _latitude_ for the bottom-right of the rectangle.  We also need to place it 1/2 way across the area, that's between `21 46  1.22 W` and `21 41 52.37 W` - so I guess it's about `21 44 0.00 W`.  Use that as the longitude for the label.

Lastly, let's mess with the other fields. We'll change the color to Brown, the symbol to `Datum`, and the label to `Half-way mark`, so we have this:
````
;TIMETEXT: KI 951212 051000.000 22 10 35.04 N 21 44 0.00 W Half-way mark
````

When you load this file, you'll see the text label shown.  The symbol is tiny though. Use the outline view to change the `Symbol Size` to `Huge`.

But, you entered the time of validity, didn't you?  So, now switch the `Time Controller` to `Snail Mode`.  As you move through the time period, you'll see the label appear just before it's specific time, and then disappear shortly afterwards. 
 


