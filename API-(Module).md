The SPARC Data Portal includes a public API module at `https://data.sparc.science/api`.

The API module is shared between all other modules of the SPARC Web Application and handles API requests for the SPARC portal. It might make sense to group API endpoints by the core, or endpoint they are a proxy for as such:

`data.sparc.science/api/<core>/<api-path>`

For example, the DAT-Core will make relevant endpoint available at `data.sparc.science/api/dat/<endpoint>`

## Access to metadata
The SPARC portal is backed by a Neo4J database that is hosted through [GrapheneDB](https://www.graphenedb.com/). The portal API provides methods to query the database by providing a layer over the neo4J Cypher querying interface. 