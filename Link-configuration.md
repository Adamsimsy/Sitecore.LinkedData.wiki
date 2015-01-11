The semantics for your data are configured using concepts. These concepts are created using **SitecoreTemplateConcept** that are configured in **/App_Start/SitecoreLinkedDataInstaller.cs** in the method **SetupConcepts**.

The following code defines the concept or predicate for the link between a **Team **and a **Player **Sitecore template:

`var concepts = new List<BaseConcept>();`

 `concepts.Add(new SitecoreTemplateConcept() { SubjectTemplateName = "team", ConceptUri = new Uri("http://football.com/team-to-player"), ObjectTemplateName = "player" });`

`container.Register(Component.For<IConceptProvider>().Instance(new SitecoreConceptProvider(concepts)).LifestyleSingleton());`

The ****SubjectTemplateName **** is **Subject** template name to match, **ConceptUri** is the **Predicate** Uri and the **ObjectTemplateName** is the **Object** template name to match.

These concepts are matched when content items are saved or rebuilt in the Link database. If no concept is matched, then the default predicate "http://sitecore.net/linkedto" is used. 