**Required List and Layer**  
	* affects the create and update methods  
	* the main retrieval method is getAnnotationsForCanvasViaLists, which returns all annos for a canvas, with layer added for each anno.  
	* the parent-nature nature of the layer-list-annotation needed to include Rails-defined mapping files in order to allow re-sequencing  
	* the list is comprised of the host-url, the layer, and the canvas, and therefore functions as a way to filter annotations    
	* when an annotation is created:  
		-      construct the list-id it should belong to (the canvas is part of the annotation, or determined by get-original-canvas if it is anno-on-anno, and the layer is passed in from Mirador along with the annotation)   
		-     search for this list  
		-     create it if it does not exist  
		-     add a mappping record to it via list_annotations_maps  

---

Note: this functionality is built-in and happens behind the scenes; requires no configuration and can be ignored by the user  
