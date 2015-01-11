The semantics for your data are configured using concepts. These concepts are created using **SitecoreTemplateConcept** that are configured in **/App_Start/SitecoreLinkedDataInstaller.cs** in the method **SetupConcepts**.

The following code defines the concept or predicate for the link between a **Team **and a **Player **Sitecore template:

`            var concepts = new List<BaseConcept>();`

            `concepts.Add(new SitecoreTemplateConcept() { SubjectTemplateName = "team", ConceptUri = new Uri("http://football.com/team-to-player"), ObjectTemplateName = "player" });`

            `container.Register(Component.For<IConceptProvider>().Instance(new SitecoreConceptProvider(concepts)).LifestyleSingleton());`