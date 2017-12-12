[[images/core-component.png]]

All the configuration of the importer must be made with system environment variables. For example, the importer expects there to be variables containing paths to local directories, URLs to Solr servers, to the email server, and so on. For this reason, there is a class that deals with reading the environment. 

The necessary data to access the Git repository is also stored in environment variables. 

[[images/di-container.png]]