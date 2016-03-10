At the heart of GraphQL is the exposure of your *data* model as a query able, connected graph. This changes our thinking about how we interact with wb services from one of 
> What endpoints does the server provide and what data do these queries return

into one more 
> What is data model that server exposes and how do I want to query it to get the information I need

This is a fundamental shift in how we think about *web services*. It's more akin the server being a database that can can connect directly to and write any query we want to get the data we need and nothing else.

The benefits that come along with this is:
* GraphQL is self documenting.
* GraphQL is [explorable](https://github.com/graphql/graphiql)
* Data fetching and Server round trips can be minimized
 * Extract the exact sub-graph of the data model you need
 * Batch these sub-graph extractions into a single web request
* Perform single or batch mutations of these sub-graphs


 