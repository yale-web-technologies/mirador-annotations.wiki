**Required List and Layer**  
* affects the create and update methods  
* the main retrieval method is getAnnotationsForCanvasViaLists, which returns all annos for a canvas, with layer added for each anno.  
* the parent-child nature of the layer-list-annotation structure uses Rails-defined mapping files in order to allow re-sequencing  
* the list is comprised of the host-url, the layer, and the canvas, and therefore functions as a way to filter annotations    
* when an annotation is created:  
    * construct the list-id it should belong to:  
        * the host url from the IIIF_HOST_URL configuration variable
        * the canvas is part of the annotation, or determined by get-original-canvas if this is anno-on-anno  
        * the layer is passed in from Mirador along with the annotation  
    * search for this list  
    * create it if it does not exist  
    * add a mappping record to it via list_annotations_maps  

* when an list of annotations on a canvas is requested via getAnnotationsForCanvasViaList:  
    * read in the canvas_id parameter  
    * fetch all the annotation_lists for this canvas  
    * iterate through each list
        * fetch all the annotations in this list
        * iterate through each annotation in list  
            * read the annotation and fetch its primary layer  
            * add annotation and layer to response structure  
    * send response

---

Note: this functionality is built-in and happens behind the scenes; requires no configuration and can be ignored by the user  
