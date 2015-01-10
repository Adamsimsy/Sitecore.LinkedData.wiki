The [Triple store configuration](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) page provides details of how the Sitecore Linked Data Module can be configured to use a HTTP triple store.

During the development of this module, it was tested using the [Sesame HTTP Connector](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) which was free, robust and easy to setup running in Apache Tomcat.

The following steps will help you to setup a Sesame HTTP Server and configure the Sitecore Linked Data module to connect to the server.

## Setup of Sesame HTTP Server
The Sesame HTTP server is available from [http://rdf4j.org/](http://rdf4j.org/).

## configure module to connect to store
Full documentation of configuration options for the Sesame HTTP Connector can b found [here](https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Storage/Sesame).

1. Edit the configuration in the file '/App_Start/SitecoreLinkedDataInstaller.cs' in the method SetupTripleStore.

2. Comment out or remove the InMemoryManager configuration:

`container.Register(Component.For<IQueryableStorage>().ImplementedBy<InMemoryManager>().LifestyleSingleton());`

3. Add the following code snippet:

`container.Register(Component.For<IQueryableStorage>().ImplementedBy<SesameHttpProtocolVersion6Connector>().LifestyleSingleton() .DependsOn(Dependency.OnValue("baseUri", "http://server_name:8080/openrdf-sesame"), Dependency.OnValue("storeID", "repository_name")));`

4. Replace 'server_name' with the address of the server.

5. Replace 'repository_name' with the name of the repository you created in your Sesame server.

6. Rebuild you Sitecore website solution, rebuild your link database and check that links are listed on the Navigate tag > Links button on the home item.