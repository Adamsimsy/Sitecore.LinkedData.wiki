The module is built on top of a library called [DotNetRDF](http://dotnetrdf.org/) which is a powerful and easy to use API for working with RDF, SPARQL and the Semantic Web.

Once you have setup the Sitecore Linked Data module by following the [Getting started](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Getting-started) guide, your solution by default will be configured to use the DotNetRDF In Memory Store (**InMemoryManager**) as the triple store (**IQueryableStorage**).

The **InMemoryManager** should only be used for development and testing. In production you would use one of the persistent [IQueryableStorage](http://www.dotnetrdf.org/api/index.asp?Topic=VDS.RDF.Storage.IStorageProvider) stores available in the DotNetRDF API.

The triple store (**IQueryableStorage**) used by the module is configured in **/App_Start/SitecoreLinkedDataInstaller.cs** in the method **SetupTripleStore**.

The **InMemoryManager** is configured with the following code line:
`container.Register(Component.For<IQueryableStorage>().ImplementedBy<InMemoryManager>().LifestyleSingleton());`

## Available persistent triple stores
As mentioned above, the DotNetRDF API has a number of implementations of the [IQueryableStorage](http://www.dotnetrdf.org/api/index.asp?Topic=VDS.RDF.Storage.IStorageProvider) which you can use.

Some of these need to be setup locally and queried direct by the API. Others which this module was created for are over HTTP/HTTPS. A full list of these providers can be found [here](https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Storage/Providers).

During the development of this module, the [Sesame HTTP Connector](https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Storage/Sesame) has been used as it is free and easily to setup and run in Apache Tomcat.

To switch out the InMemoryManager, simply replace the line:
`container.Register(Component.For<IQueryableStorage>().ImplementedBy<InMemoryManager>().LifestyleSingleton());`

With the example for Seasame:

`container.Register(Component.For<IQueryableStorage>().ImplementedBy<SesameHttpProtocolVersion6Connector>().LifestyleSingleton()
            .DependsOn(Dependency.OnValue("baseUri", "http://server_name:8080/openrdf-sesame"), Dependency.OnValue("storeID", "repository_name")));`

 