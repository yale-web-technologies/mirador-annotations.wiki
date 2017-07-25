**Versioning**

The Annotation Server has a simple built-in versioning feature. When an annotation, list or layer is updated or deleted through the corresponding Rails controller CRUD methods,
the original record is added to a versioning record with a version number.   

All three of these use the same model and table, called  **anno_list_layer_version**.  

This table contains these fields:

1) id
2) type
3) content
4) version

The **type** specifies whether this record is an annotation, list or layer.  

The **content** contains all (or most) of the real content of the versioned record.  

The **version** specifies which version of the record this is.  

This feature has occasionally come in handy when the user inadvertently updates or deletes a record. 