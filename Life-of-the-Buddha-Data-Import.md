**Life of the Buddha Data Import**
---
When software development for the Life Of The Buddha started, the faculty members running the project already had a spreadsheet on Google Drive, which acted as their system of record for the annotations they had entered, and were entering, against the panel images.  
We initially populated the annotations, lists and layers from this project using:
* the text from this spreadsheet
* later, we added svg data culled from hand-drawn annotation shapes by a graphic artist using Adobe Illustrator

It's useful to think of the Life Of The Buddha annotations as belonging to two types:
1) the "shape" annotations, drawn from the svg data, which act as a "canopy" of chapters and scenes against the backdrop of the canvas (which is the panel image).
These chapter and scene annotations (scenes are subsections inside of chapters) act as targets (i.e. the ['on']['full'] annotation element contains the annotationId) for the text annotations loaded from the spreadsheets.

2) the text annotations imported in from the spreadsheet. The annotation_id will look something like: 
http://localhost:5000/annotations/Panel_1_Chapter_1_Scene_1_2_Secondary/Tertiary Canonical Source
and the ['on']['full'] element will look something like:
{"@type"=>"oa:Annotation", "full"=>"http://localhost:5000/annotations/Panel_1_Chapter_1_Scene_1"}

---

Each of these loads is run in a Rails rake task in /lib/tasks:  
**Text Annotations**
* **Initial Load**: ImportLotB.rake: example: **heroku run rake importLotB:LoTB_annotations[11,11]**.
In this example the rake task would expect there to be a file in the **/importData/LOTB_Spreadsheet_ReLoad_7-2017** directory called **'lotb_ch11.csv'**
The .csv files come from directly downloading from the spreadsheet from within the spreadsheet plug-in's file menu:  Download as: comma-separated value.
Then rename and move the transferred file to the /importData/ subdirectory.  The rake task can be easily modified to look for the files in any directory.
This task not only creates the text annotations, but will also create the chapter and scene annotations (with no svg data) by using the data in the first three columns:  
    * Panel  
    * Chapter  
    * Scenes  

The other columns in each row each become an annotation with a layer type for that column:  
    * Sun of Faith - Tibetan  
    * Sun of Faith - English  
    * Inscription - Tibetan  
    * Inscription - English  
    * Manual - Tibetan  
    * Manual - English  
    * Main Canonical Source  
    * Secondary/Tertiary Source(s)  
    * Scene Working Notes  

There may be several rows in the spreadsheet each having the same panel, chapter and scene. To handle this, a sequence number is added to the constructed annotation_id.
Example: **http://localhost:5000/annotations/Panel_1_Chapter_1_Scene_1_2_Inscription_English** means that it is the second Inscription_English annotation for Panel 1, Chapter1, Scene 1

**Note: there is no technical need for these semantic id unique portions; they were used to help develop this process and can aid in subsequent troubleshooting, but generally the unique portion of the annotation id is a generated guid**

---

* **ReLoad** : importLotBReload.rake: example **heroku run rake importLotBReload:LoTB_annotations[1,10]**
This will reload chapters 1-10 if the correctly named files exist in the specified subdirectory.
This is basically the same as the initial load except that instead of creating the "canopy" of chapter and scene annotations as it runs, it just writes the  annotations being reloaded only.
Before this is run, the existing records in the annotations and list_annotations_maps tables for the chapter(s) being re-loaded must be deleted.   

---

Here is the recommended procedure for reloading annotations, including backing up the database first:  

1) backup the database (see wiki page **Backups**)  
2) Download each chapter to be loaded from the LOTB google docs spreadsheet, save as csv, move and rename as per above in initial load
3) in the database run these two delete queries:  

	   **Delete from list_annotations_maps first!**  
      **be careful with Chapters 2 & 3, the query below will delete for all chapters 20-39 as well!**  

	delete from list_annotations_maps  
	where annotation_id in(select annotation_id from annotations  
	where annotation_id like '%Chapter_XX%'  
	and "on" not like '%oa:Svg%')  

	delete from annotations  
	where annotation_id ike '%Chapter_XX%'  
	and "on" not like '%oa:Svg%'  

4) run the rake task:  
	- heroku run rake importLotBReload:LoTB_annotations[XX,XX]  
5) to see how it looks from Mirador, go into the heroku instance /SETTINGS config variables and set "USE_REDIS" = "N"  
6) when it looks good, re-run setRedisKey (see wiki page Redis Caching), and turn "USE_REDIS' back on so that is refreshed with the new data

---

**Adding SVG to the Chapter and Scene Annotations**
Rake task: **updateSvg.rake**  
Example: **heroku run rake updateSVG:SVG_update** 

This is basically an update function which adds the svg data to an existing chapter or scene annotation.  The assumption is that this annotation will already exist; probably having been created by the initial load_annotation rake task above.  In that case, the annotation would have no SVG data yet.
The SVG data file is basically a bunch of SVG data strings, preceded with a Chapter and optionally Scene numbers.  There will normally be one file for each panel, so the panel is assumed from the filename.
The input file needs to be prepared with these two steps:
1) replace all double quotes with single quotes, using an editor.  The svg data becomes part of a larger string whole integrity is broken unless this is done.
2) Replace the line preceding the svg data with an actual annotation_id string constructed from the preceding line.
Example if the top line is 6,2 and this file is for Panel 1, then construct an annotation_id like this:
**http://localhost:5000/annotations/Panel_1_Chapter_6_Scene_2**
The url of course should come from the expected host url.
Paste this annotation_id in front of the svg stanza and add a comma, then remove the top line for each one.

When this rake task is run, it will update the Chapter or Scene annotation with either its initial SVG value (in the ['on']['selector'] element) or the new one read in.












