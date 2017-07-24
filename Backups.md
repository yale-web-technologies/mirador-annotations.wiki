Backups are currently handled via heroku's default postgres backup procedure.  There is an automated procedure to create backups each day of the week.  

***

When milestone backups are needed, we can do a manual backup from the heroku pg: command line:  
     * heroku pg:backups capture  
     * heroku pg:backups download  
          * this creates latest.dump in local (project root) directory  
     * rename latest.dump in project root including a project specifier and copy this to new box folder:  
          * <https://yale.app.box.com/files/0/f/29123933004/Life_of_the_Buddha>    
          * this box folder is currently used for any project so the filename needs to specify the project  
