**Drupal Integrations**  

The AnnoServer interacts with the Drupal Project Manager as follows:  

---

* From the AnnoServer to the Drupal Project Manager:  
    * Annotation Feeds Used to populate and enable SOLR search:  
        * AnnosNoResource  
        * AnnosResourceOnly  
    * These feeds are implemented as:  
        * methods in the annotations model:   
            #feedAnnosNoResource    
            #AnnosResourceOnly  
        * these methods are called via rake tasks in /lib/tasks:  
            * :loadAnnotationsToSolr:csvAnnosNoResource   
            * :loadAnnotationsToSolr:csvAnnosResourceOnly   
    * these tasks are run in the default Heroku Scheduler; currently set to run every hour  
    * both of these use the model methods to:  
        * create a csv file  
            * download the csv file to an Amazon AWS S3 bucket:  
            * the S3 bucket connection information is stored in the environment configuration variables:  
                * S3_Bucket  
                * S3_Bucket_Folder  
                * S3_Key  
                * S3_Secret  

---

* From the Drupal Project Manager to theAnnoServer to the:  
    * Set all the layers entered by the Drupal Project Manager user for a given group (called "project' in the Drupal Project Manager  
        * method **annotation_layers_controller#setCurrentLayers** is called  
            * this method creates new layers as needed and populates the GroupLayer model to associate layers with groups  
            * in the **annotation_layers_controller#index** method, "group" is an optional parameter so that Mirador can ask for all layers for a specific project/group
