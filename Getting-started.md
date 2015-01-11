##1. Install Nuget package

You can easily install the Sitecore Linked Data module into your solution using the [Nuget package](http://www.nuget.org/packages/Sitecore.LinkedData/).

To install Sitecore Linked Data Library, run the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console):

`PM> Install-Package Sitecore.LinkedData`

Alternatively you can add the package using 'Manage NuGet Packages...' in your Sitecore website application project. 

## 2. What's added to your solution

The NuGet package installation will install the following files into your solution:
* **/bin/LinkedData.dll**
 * The core DLL for the module. 'Sitecore.' prefix removed as some TDS versions won't deploy dlls starting 'sitecore*.dll'.
* **/App_Start/SitecoreLinkedDataInstaller.cs**
 * WebActivator Installer that sets up various configurable Sitecore Linked Data components in your IoC controller of choice
* **/App_Config/Include/SitecoreLinkedData.config**
 * Replaces Sitecore Link Database with LinkedData Database and also adds Hook for flushing read/writes to LinkData store.
* **/sitecore/shell/Applications/Content Manager/Galleries/Links/Gallery Links.xml**
 * Replaces Sitecore list of links in Content Editor with LinkData link list including predicates.
 
## 3. Configuring the module
There is only one file added to your solution which you use to configure the module. This file is '**/App_Start/SitecoreLinkedDataInstaller.cs**'.

The following configuration is available:
* [Triple store configuration](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration)
* [Concept configuration](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Link-configuration)

## 4. What next...?
Why not start by using the [example content](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Example-content), the example [link configuration](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Link-configuration) in SitecoreLinkedDataInstaller.cs and the [code examples](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Code-examples).