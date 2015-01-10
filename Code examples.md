All code examples are written to work with the [example content](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Example-content) package.

## Making a Sparql query
All queries to the [triple store](https://github.com/Adamsimsy/Sitecore.LinkedData/wiki/Triple-store-configuration) are made using [SPARQL](http://en.wikipedia.org/wiki/SPARQL), which is an RDF query language. 

For examples of complex SPARQL queries see [here](http://www.w3.org/2009/Talks/0615-qbe/).

To make a query in a Sitecore Layout, Sublayout or controller, you need to get the SitecoreLinkDataManager for the current context. This can be done using the following code:

`var factory = DependencyResolver.Instance.Resolve<SitecoreManagerFactory>();`

`var manager = factory.GetContextWebDatabaseDataManager();`

You then can make two types of Query. A TripleQuery or a ResultSetQuery.

### TripleQuery
A TripleQuery is used for SPARQL **CONSTRUCT** queries and returns an IEnumerable<Triple>.

The following code example selects all Players that are linked to a Team (context Sitecore item):

`string sparqlQuery = "CONSTRUCT {{ <{0}> ?p ?players }} WHERE {{ <{0}> ?p ?players .}}"`

`string formattedQuery = String.Format(sparqlQuery, SitecoreTripleHelper.ItemToUri(Sitecore.Context.Item));`

`SparqlQueryParser sqp = new SparqlQueryParser();`

`SparqlQuery query = sqp.ParseFromString(formattedQuery);`

`IEnumerable<Triple> triples = manager.TripleQuery(query);`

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
A ResultSetQuery is used for SPARQL **SELECT** queries and returns a SparqlQuerySet.

The following code example selects all Players that are linked to a Team (context Sitecore item):
`string sparqlQuery = "SELECT ?player WHERE {{ <{0}> ?p ?player .}}"`

`string formattedQuery = String.Format(sparqlQuery, SitecoreTripleHelper.ItemToUri(Sitecore.Context.Item));`

`SparqlQueryParser sqp = new SparqlQueryParser();`

`SparqlQuery query = sqp.ParseFromString(formattedQuery);`

`SparqlResultSet resultSet = manager.ResultSetQuery(query);`

Then to display each variable for each selected result in a webform literal, use the following code:

                    `foreach (SparqlResult result in resultSet)`
                    `{`
                        `foreach (var variable in result.ToList())`
                        `{`
                            `var sitecoreNode = variable.Value.ToSitecoreNode();`

                            `if (sitecoreNode != null)`
                            `{`
                                `litSparqlQueryResult.Text += string.Format("Key: {0} Value: <a href=\"{1}\">{2}</a><br/>",`
                                    `variable.Key, LinkManager.GetItemUrl(sitecoreNode.Item), sitecoreNode.Item.Name);`
                            `}`
                            `else`
                            `{`
                                `litSparqlQueryResult.Text += string.Format("Key: {0} Value: {1}<br/>",`
                                    `variable.Key, variable.Value.ToString());`
                            `}`
                        `}                        `
                    `}` 

## Writing triples
to write a triple you first need to get a SitecoreLinkedDataManager. You can use the following code to get the current context SitecoreLinkedDataMager:


`var factory = DependencyResolver.Instance.Resolve<SitecoreManagerFactory>();`

`var manager = factory.GetContextWebDatabaseDataManager();`

Then you can use the following code to create a Triple and write it to the repository:
`var g = new Graph();`

`IUriNode sub = g.CreateUriNode(new Uri("<http://football.com/team/arsenal>"));`

`IUriNode pred = g.CreateUriNode(new Uri("<http://football.com/team-to-player>"));`

`IUriNode obj = g.CreateUriNode(new Uri("<http://football.com/player/theo-wallcot>"));`

`var triple = new Triple(sub, pred, obj);`

`manager.WriteTriple(triple);`