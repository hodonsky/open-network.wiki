# Orchestration

The idea of using an independent OCPP data set, an application layer dataset, a business layer data set, and most likely some segregated system databases with IaC deploying it, might be the solution. Or you might just be missing a solid orchestration abstraction with a dependable data root for you network layout.

Obviously this is for current networking and could evolve over time to an even simpler answer. Could we choose a different approach yes of course. We could terminate into a Postgres dataset. However when speed is an issue and indexing complexity needs to be reduced making sure almost all transactions don't exceed 3ms. Now retrieving this data can be referenced directly in whatever other schema you need be it TimeSeries, Relational or Document storage. Also it can be duplicated if needs be for another dataset and having this be used as a source of truth for a tool like Grafana/Kibana, PowerBi, tableau, or something quite custom like Cytoscape.js

Now that's out of the way, here it is:

## Nginx

Putting this as close to the edge was important, but security was also important. So Nginx was a no-brainer also it implements Lua pretty well, and with this we can add logical layers to directing traffic and applying security layers for exchanges.

I'm sure this isn't the most efficient (still pretty snappy) because it could be kept locally on reference and pulled or pushed or something, but I also wanted some flexibility as well. If you want to modify this to pull from any other data set, this is where you'd do that. Feel free to add that, however if you do, we ask that you abstract a configuration for this and make a PR so that others can help contribute to your work. Plus... free feedback, and helping the tool that's helping you. Seems like the right thing to do.

![Logic Diagram](https://raw.githubusercontent.com/gist/hodonsky/a88ce94add90051b4d71e2bd90cf29a4/raw/a1ffddf3b650bce1dfdbda3f8374f2734ad6b942/nginx_lua_broker.svg)

This diagram is a light overview because it's incomplete. This is the prototype only. It needs to be extended to be a comprehensive implementation of the orchestrator. So there's more to come on that and it's complexity.

### Cert Exchange

#### None - OCPP Security 1: Basic
Username & Passphrase - Sometimes you gotta do what you gotta do. But if you look at this, it doesn't require TLS, because that's Level 2. That means you're transacting in plain text. So don't do this. It's asking for your network to be taken down. 

#### TLS - OCPP Security Level 2: Encrypted
Wrapping your connection in TLS/SSL has been standard for quite some time now. Give yourself a public cert from a CA ( don't be your own CA, or use private certs, it's a pain  even though this library is made to do that on Level 3 )

#### PKI - OCPP Security Level 3: Key Exchange
Ahhh, this is where it's supposed to be and this is why there's such complexity at the broker. It would be pretty easy to place the incoming connections and keep knowledge of them much closer and still be able to do this, but this can also give you a network understanding.

#### Requirements for PKI
* Server Registering itself with database
* Server distributes key
* Charger ssl key pre-registered with database: This is so that the charger cert can match.

#### Process
* OCPP server connects to Neo4J & forwards self signed cert.
* Charger Cert is registered with Neo4J by SerialNumber ( there will be an admin tool [one at a time] and API [bulk/automation] for this )
* Charger connects to Nginx
* Nginx contacts Neo4J for OCPP Server hostname (should be internal because it shouldn't be accessible from public network space) & cert
* Nginx forwards the connection to the OCPP Server with ssl_verify and the cert path.
* Charger connects with OCPP Server
* OCPP Server checks cert in Neo4J
* OCPP Server creates relationship in Neo4J between EVSE Node & OCPP Service Node

## Network Map Example

### Straight out of the NEO4J browser.

The Sites, groups, evses (see the serial numbers), and connectors are pre-populated, assuming there is some "registration process" involved in the chargers.

The OCPP Service automatically registers itself.

The Charger connects to the orchestrator, the orchestrator asks Neo4J for the OCPP service with the least amount of relationships ( or already existing charger connections ). The response from that request populates the connection pipeline for the charger to the service. Once the charger connects and properly authenticates the OCPP service updates Neo4J with the connections relationship.

Why is this important? This means that the Level 3 security is being not being automated by the Nginx orchestrator, using the Neo4J dataset to organize the certs and distribution based on the existing network map. That can't be the long term plan either. The OCPP service must register with the data set in this case Neo4J because the service alone can determine it's connection start, termination and persistence.

![Network Map Example](https://raw.githubusercontent.com/gist/hodonsky/96a20447630be19821244db6cc91b7c8/raw/bc1cc02c41e717dab5d8b1f42f5c41698cb9f8ba/neo4j-network-graph.svg)


