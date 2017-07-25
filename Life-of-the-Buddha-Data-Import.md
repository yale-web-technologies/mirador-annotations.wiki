**Life of the Buddha Data Import**
---
When software development for the Life Of The Buddha started, the faculty members running the project already had a spreadsheet on Google Drive, which acted as their system of record for the annotations they had entered, and were entering, against the panel images.  
We initially populated the annotations, lists and layers from this project using:
* the text from this spreadsheet
* later, we added svg data culled from hand-drawn annotation shapes by a graphic artist using Adobe Illustrator

It's useful to think of the Life Of The Buddha annotations as belonging to two types:
1) the "shape" annotations, drawn from the svg data, which act as a "canopy" of chapters and scenes against the backdrop of the canvas (which is the panel image).
These chapter and scene annotations (scenes are subsections inside of chapters) act as targets (i.e. the ['on']['full'] annotation element contatins the annotationId) for the text annotations loaded from the spreadsheets.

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

* **ReLoad** : importLotBReload.rake: example **heroku run rake importLotBReload:LoTB_annotations**
This is basically the same as the initial load except that instead of creating the "canopy" of chapter and scene annotations as it runs, it looks up the annotation being reloaded and just updates it.

---

**Adding SVG to the Chapter and Scene Annotations**










