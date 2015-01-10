A package is available which contains examples templates, content and components to  get started with the module.

The test content is based on football leagues, teams, players and news.

## Steps to install

1. Ensure that you have installed the Sitecore Linked Data module into your Sitecore visual studio solution by following the [Getting started](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Getting-started) guide.

2. Keep the example [Link configuration](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Link-configuration) for the football example content.

3. Setup a vanilla instance of Sitecore using the excellent [Sitecore Instance Manager (SIM)](https://marketplace.sitecore.net/Modules/Sitecore_Instance_Manager.aspx?sc_lang=en).

4. Build and deploy Sitecore visual studio solution to vanilla Sitecore instance.

5. Download the update installation wizard package from [here](https://github.com/Adamsimsy/Sitecore.LinkedData/blob/master/LinkedData.TDSMaster/Package_Release/LinkedData.TDSMaster.update).

6. Install the package using the updated installation wizard (http://sitecore_instance_name**/sitecore/admin/UpdateInstallationWizard.aspx**). Note this is different to the 'Installation wizard' which installs packages.

7. Publish everything.

8. Rebuild all link databases. Control panel > Database > Rebuild link databases.

9. Validate setup by searching for the item 'premier league' in the content editor, selecting the item and checking links and predicates are displayed by clicking Navigate tab > Links button.

## What next...?
Once you have setup the module and the example content, try out the [code examples](http://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Code-examples).