The module is built on top of a library called [DotNetRDF](http://dotnetrdf.org/) which is a powerful and easy to use API for working with RDF, SPARQL and the Semantic Web.

Once you have setup the Sitecore Linked Data module by following the [Getting started](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Getting-started) guide, your solution by default will be configured to use the DotNetRDF In Memory Store (**InMemoryManager**) as the triple store (**IQueryableStorage**).

The **InMemoryManager** should only be used for development and testing. In production you would use one of the persistent [IQueryableStorage](http://www.dotnetrdf.org/api/index.asp?Topic=VDS.RDF.Storage.IStorageProvider) stores available in the DotNetRDF API.

The triple store (**IQueryableStorage**) used by the module is configured in **/App_Start/SitecoreLinkedDataInstaller.cs** in the method **SetupTripleStore**.

The **InMemoryManager** is configured with the following code line:
`container.Register(Component.For<IQueryableStorage>().ImplementedBy<InMemoryManager>().LifestyleSingleton());`

