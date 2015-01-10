All code examples are written to work with the [example content](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Example-content) package.

## Making a Sparql query
All queries to the [triple store](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) are made using [SPARQL](http://en.wikipedia.org/wiki/SPARQL), which is an RDF query language.

To make a query in a Sitecore Layout, Sublayout or controller, you need to get the SitecoreLinkDataManager for the current context. This can be done using the following code:

`var factory = DependencyResolver.Instance.Resolve<SitecoreManagerFactory>();`

`var manager = factory.GetContextWebDatabaseDataManager();`

You then can make two types of Query. A TripleQuery or a ResultSetQuery.

### TripleQuery
A TripleQuery is used for SPARQL **CONSTRUCT** queries and returns a SparqlQuerySet.

The following code example selects all Players that are linked to a Team (context Sitecore item):

`var sparqlQuery = "CONSTRUCT {{ <{0}> ?p ?players }} WHERE {{ <{0}> ?p ?players .}}"`

`var formattedQuery = String.Format(sparqlQuery, SitecoreTripleHelper.ItemToUri(Sitecore.Context.Item));`

`var sqp = new SparqlQueryParser();`

`var query = sqp.ParseFromString(formattedQuery);`

`var triples = manager.TripleQuery(query);`

There is also a helper which can be used to convert the triples from `IEnumerable<Triple>` to `List<SitecoreTriple>`. These SitecoreTriples convert the URIs for Subject and Object to a Sitecore Item:

`List<SitecoreTriple> sitecoreTriples = triples.ToSitecoreTriples();`

Then in your webform view, you can render this list of triples with the following markup:

`<% foreach (var sitecoreTriple in sitecoreTriples) { %>`

`Subject: <a href="<%= LinkManager.GetItemUrl(sitecoreTriple.SubjectNode.Item) %>"><%= sitecoreTriple.SubjectNode.Item.Name %></a>`

`Predicate: <a href="<%= sitecoreTriple.PredicateNode.ToString() %>"><%= sitecoreTriple.PredicateNode.ToString() %></a>`

`Object: <a href="<%= LinkManager.GetItemUrl(sitecoreTriple.ObjectNode.Item) %>"><%= sitecoreTriple.ObjectNode.Item.Name %></a><br />`

`<% } %>`

This will then render the following on the Arsenal team page:

`Subject: Arsenal Predicate: http://football.com/team-to-player Object: Theo Walcott`

`Subject: Arsenal Predicate: http://football.com/team-to-player Object: Mezut Ozil`

`Subject: Arsenal Predicate: http://sitecore.net/linkedto Object: News stories to this item`

### ResultSetQuery



For more SPARQL examples and documentation see [here](http://www.w3.org/2009/Talks/0615-qbe/).

## Writing triples