**Appliation Architecture**  

The AnnotationServer is a Ruby On Rails application, with the typical MVC structure.  

Since it is a back-end server it has the typical models and controllers but does not currently use any views. There are several environment configuration variables (documented in readme) and makes extensive use of rake tasks for various purposes.  

Besides the application code itself, other components include:  
* a relational database.  In the current Heroku implementations, Postgres is used, but the AnnoServer, like most Rails apps, is database agnostic.  The connection info is store in the /config directory in the databases.yml file.  
* the default Heroku scheduler to run feeds. The only clear options are every ten minutes, hourly or daily. 
* optionally, REDIS can be used as a back-end cache.  
