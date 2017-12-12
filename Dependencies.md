In some of the previous images, you saw that the Solr importer optionally uses a project-specific plugin. Thus, the arrow went from the importer to the plugin. This direction of dependency is correct, but only at runtime. At compile time however, the direction is inverted, as shown in the next picture.

[[images/dependencies.png]]