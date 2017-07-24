**User Defined Resequencing**  

The AnnoServer allows for re-sequencing of annotations within a list designating a layer and canvas. This is meant to pair with our extended Mirador user function which allows the user to re-sequence the annotations in an annotation window by manually moving them up and down in the display.  

The resequence method is **annotation_lists_controller#resequence_list**.  
*      * reads in a layer_id, canvas_id and an array of annotations  
*      * identifies the annotation_list which holds these annotations based on the layer and canvas id's  
*      * deletes the current annotations for this list by deleting the records in the list_annotations_maps file    
*      * re-sets the list_annotations_maps file using the passed-in array of annotations to re-write the records in the order received  
*      * responds with the list_id  

---

Note: this method could be made more robust by including validation logic to ensure that the number of annotations received matches the number of annotations retrieved for the list, and checking the annotation_id's received versus the annotation_id's fetched before deleting.
