Once you have setup the module by following the [Getting started](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Getting-started) guide, your solution by default will be configured to use an In Memory Store (**InMemoryManager**) as the triple store (**IQueryableStorage**).

The **InMemoryManager** should only be used for development and testing. In production you would use a Store that is persistent.

## Where to configure
The triple store (**IQueryableStorage**) used by the module is configured in **/App_Start/SitecoreLinkedDataInstaller.cs** in the method **SetupTripleStore**.