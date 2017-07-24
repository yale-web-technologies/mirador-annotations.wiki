**Access Control**

AnnotationServer was originally written to address access control via:  
* Authentication: IIIF Authn: CAS-enabled via Omniauth and Devise; local user table for Devise; contains code to enable it to use token-based IIIF authentication   
* Authorization: Webacls: creates webacls via CanCanCan (https://github.com/CanCanCommunity/cancancan) based on user groups to determine if the calling user has access to a given resource.  This allows for resource-level authorization.  

These are currently disabled to allow ongoing project development in other areas, and an API-token-passing scheme is currently in design phase to control access control between Mirador, Drupal Project Manager and AnnotationServer.