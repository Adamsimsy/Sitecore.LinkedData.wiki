The [Triple store configuration](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) page provides details of how the Sitecore Linked Data Module can be configured to use a HTTP triple store.

During the development of this module, it was tested using the [Sesame HTTP Connector](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) which was free, robust and easy to setup running in Apache Tomcat.

The following steps will help you to setup a Sesame HTTP Server and configure the Sitecore Linked Data module to connect to the server.

## Setup of Sesame HTTP Server
The Sesame HTTP server is available from [http://rdf4j.org/](http://rdf4j.org/).

It runs within a Java Servlet Container that supports Java Servlet API 2.4 and Java Server Pages (JSP) 2.0, or newer. A stable version of [Apache Tomcat](http://tomcat.apache.org/) is recommended.

1. Setup your instance of Apache Tomcat on either Linux or Windows. Details available from [Apache website](http://tomcat.apache.org/tomcat-7.0-doc/setup.html).

2. Download the Sesame SDK from [here](http://sourceforge.net/projects/sesame/files/latest/download?source=files).

3. Unpack Zip an copy 'openrdf-sesame.war' and 'openrdf-workbench.war' files into the Apache Tomcat webapps folder.

4. Stop and Start Apache Tomcat which will unpack and install the .war files.

5. Check Sesame openrdf server is running 'http://tomcat_server_address:8080/openrdf-sesame/repositories' which will download a 'repositories.srx' if running.

6. Check Sesame workbench is running 'http://tomcat_server_address:8080/openrdf-workbench' which will show admin interface if running.

7. Create a new repository for Sitecore Linked Data module in the Sesame Workbench by clicking 'New Repository', Select 'Type: In Memory Store' and entering an ID for your repository 'sitecore-linked-data'.

8. Your new empty Sesame HTTP repository has been created, ready for configuration in the next section.

Additional details available from [Sesame website](http://rdf4j.org/sesame/2.7/docs/users.docbook?view#chapter-server-install).

## Configure module to connect to store
Full documentation of configuration options for the Sesame HTTP Connector can be found [here](https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Storage/Sesame).

1. Edit the configuration in the file '/App_Start/SitecoreLinkedDataInstaller.cs' in the method SetupTripleStore.

2. Comment out or remove the InMemoryManager configuration:

`container.Register(Component.For<IQueryableStorage>().ImplementedBy<InMemoryManager>().LifestyleSingleton());`

3. Add the following code snippet:

`container.Register(Component.For<IQueryableStorage>().ImplementedBy<SesameHttpProtocolVersion6Connector>().LifestyleSingleton() .DependsOn(Dependency.OnValue("baseUri", "http://server_name:8080/openrdf-sesame"), Dependency.OnValue("storeID", "repository_name")));`

4. Replace 'server_name' with the address of the server.

5. Replace 'repository_name' with the name of the repository you created in your Sesame server.

6. Rebuild you Sitecore website solution, rebuild your link database and check that links are listed on the Navigate tag > Links button on the home item.