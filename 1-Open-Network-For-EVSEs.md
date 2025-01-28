# Welcome to OpenNetworkForEVSEs
### Code Name: EZCharge

Developing proper EVSE Networks has shown to be not as straight forward as meeting specifications. Not only do Specs move forward with the technology and regulation but innovation also needs to happen around these specs. Then, hardware wares out, systems that have been piecemeal together have updates that no longer sync and vendors disappear quicker than customers. We should not be serving business in a network, we should be serving the drivers and site hosts first, truly the customers. Allowing an exchange of goods (utility in this case) for money is a long trusted tradition and has nothing to do with organizational structure. The NTEP program alone speaks to this on hardware requirements being met for the public regardless of technology. The OpenADR alliance for power is a great example and also part of the tooling for EVSEs. How can we use these standards along with OCPI to create an open network that also aligns with users so they can use a single network or application for their charge sessions and EV energy management.

## OpenNetwork

* [Node Gateway](https://github.com/hodonsky/node-gateway)
* [Node Service](https://github.com/hodonsky/node-service)

...is an open source Service Oriented Architecture built with TypeScript(NodeJS) and RabbitMQ in Docker containers with suggested automation protocols and approaches though not opinionated.

* [Example](https://github.com/hodonsky/node-soa-example)

Using this architecture, with an orchestrator at the load-balancer ingress with direct access to a database (Neo4J in this case) allows the infinite horizontal scale for OCPP services with cluster style awareness. This means the amount of network traffic is only capped at your scale strategy and predictability of network traffic. The best part is because the load balancer itself isn't the dataset, those can also scale indefinitely horizontally.

With the Open Network, and the orchestrated OCPP ( with Level 1, 2 & 3 Security implementations ) not only is this network secured end to end from EVSE to Load Balancer, then Load Balancer to one of the OCPP Services.

## OCPP Service(s)

* [OCPP Service](https://github.com/hodonsky/evse-resources/tree/master/ocpp-service)
* [OCPP Orchestrator](https://github.com/hodonsky/evse-resources/tree/master/nginx)

This can work with preexisting OCPP services, but monoliths will not be supported ( such as SteVe ) simply by the nature of their siloed data set is incompatible with this approach... Of course any monolith can be re-written, but we are here to work through the nature of the architecture not application layers. Those will be later on or in other Wikis.

The OCPP service will be mostly a hook for the websocket connection as well as a self contained data interpreter and transformer on a shared data set. The OCPP service reports to Neo4J for network structure and leverages ElasticSearch for EVSE Published data storage. This will also require a GUI to interace with, but that isn't "required" so we will leave that for the SOA in the applicaiton layer and target the "OCPP service cluster"

## EVSE Firmware and Simulator

* [EVSE Firmware](https://github.com/hodonsky/evse-resources/tree/master/evse/node-app)
* [Alpine Build](https://github.com/hodonsky/evse-resources/tree/master/evse/os-alpine)

There is one last part that we needed to make sure this all works... the EVSE itself. Almost every EVSE out there is either a fork of some of the repo's out there, or totally proprietary. Even if you're implementing one of the public repos the support for what you need leaves you bringing in your own engineers or outsourced resources. If you're looking for an EVSE simulator, you've run into the problem that you either make your own or you use the public repositories out there. There isn't a good one. No good EVSE simulator. Some okay ones, but absolutely nothing comprehensive that works. Even if they did, they would never properly emulate the hardware. We need to get to this point so that before anything even hits hardware it's tested thoroughly as though the hardware existed.

This is why we're also bringing an EVSE built with dependency injection in TypeScript, from hardware components to data transports. You will be able to expose a device tree(formatted or blob) directly to the application layer, and allow for hardware use. This means using hardware emulators could now simulate proper screens, LEDs, Relays, Power Meters, any of the comms (BLE, WiFi, BLE etc...) and of course the connectors.
Starting with Level2 (AC EVSEs) simply because the hardware in Level3(DCFC) is not only more complex but often split into Power Cabinet and Distributors. This means power and load management within the EVSE instead of across EVSEs.

## Smart Charging
Did I miss anything...?
...oh yeah, smart charging.
Of course that will be supported, however we're going a step further with...

### Preconditioning ( Inbound )
Communications with the EV ( probably some public APIs, we'll consider this as well ) can allow for multiple things. At least at the application layer we can update the EV to let it know that it can prepare the battery for charging upon arrival with distance and time calculations. 

### Preconditioning ( Outbound )
However that leaves fleets with a largely missing component. Loss of SoC upon deployment if the charger stops deploying energy and cools the battery before roll out. With a cold battery on a fleet vehicle you can loose up to 20% SoC at roll out. That's worth investing in. We're putting together a communications protocol that doesn't exist yet to reverse time these charges and monitoring system to allow the vehicle to be deployed in a 'ready' state based on it's charging curve. Energy costs will only go up and this will become essential not only in a monetary way but in an efficiency way for round trips.

## Application Features ( Road Map )
Everything else you can expect an application layer network we will have in the following RoadMap. Please find more information there on progress as well. The point is to make a comprehensive EVSE simulator to help us drive a comprehensive open network. We're writing it to be inherently extensible. If you have extra hardware, or components or want to extend functionality that we haven't done... first we'd love for you to submit a PR, but if you just don't have the time that's okay, go for it. Extend away at the base classes, and keep relying on DI, and it could help the whole community(if you PR). As an EV driver I can simply say it's necessary.

# Conclusion

## What does this all mean?

* [Alpine Wrapper](https://github.com/hodonsky/evse-resources/tree/master/evse/os-alpine)

This means you will also be able to use it on a production EVSE as well. We're writing an Alpine wrapper for the NodeJS (TypeScript) application layer. This will allow you within any hardware that can support Alpine linux ( disk and memory min reqs to come later ) and expose a device tree with actual serial, rs486, or tcp you can access that hardware. There should be little to no mapping outside of that (more on this later). And yes, we will make this a docker container as well to make your development lives easier.

## Puzzle Pieces
Now we have: An EVSE simulator firmware(NodeJS), EVSE firmware(NodeJS), OCPP Service(NodeJS), OCPP LoadBalancer & Orchestrator(Nginx+Lua), Service Oriented Architecture (NodeJS) and Application layer ( sending commands to the OCPP service, and visualizing charger network). This should just be everything anyone needs to get up and running. We're going to deploy this in AWS using Terraform, that means IaC prepped.

When we're at a solid 1.0 we should be able to download, put in your AWS information or credentials and deploy to your own domain and have a 1&1 running in less than an hour. Do we expect you to do this? No... absolutely not. Because it's free and we're already hosting it here: openevse.ho2.life

## Current Architectural State - Diagram

* [Architectural Diagram](https://lucid.app/lucidchart/ecfe51a4-54b5-431e-bc09-37050c486a47/edit?viewport_loc=965%2C-420%2C1090%2C988%2C0_0&invitationId=inv_c58837df-1a58-4299-8d9a-aea62b22ca39)

![Complete Arch Diagram](https://raw.githubusercontent.com/gist/hodonsky/a673b1d58ba4eb85cba4672a8b936625/raw/f937113c4777300a4bfc306ec45a5706a2d30a48/current_architecture.svg)


## Eventually

* **EVSE Simulator GUI:** We don't have plans for a GUI for the EVSE simulator yet, that will come after we finish the programatic approach. If you want to contribute to this, reach out to us so we can strategize on it's location in the architecture & deployment strategy. It will most definitely live in a CDN instead of active container or server. No reason to serve flat files from a service/service since the 1990s.

* **Charge With Google:** As soon as we can integrate with Google's custom API for EVSE's and availability, and OCPI allowing all chargers on network or mixed networks to be started through Google Maps.

* **Multiple Languages Support:** Spanish first, then by market

* **Multiple Currency Support:** We are starting in USD, but since the network doesn't touch the money it should be pretty simple to extend this functionality once in place for USD

* **Multiple Existing Network Support:** Add ChargePoint, Blink, or EVGo networks to the process so users don't have to open multiple apps, including PlugShare, there should end up being no need for such an app. We will either do OCPI directly with them or use forwarded credential pathways for "automation" of network value. This will help with the old "Cable Company Packages" issue. 


# Closing

## We didn't forget about you...

...electricians, resellers, installers, owner operators, or building management system operators and Fleet operators.

### Electricians, Resellers, Installers...

...we got you. The permissions structure will be setup so that the organizations, sub-orgs, site hosts will be able to give you access with your work or personal email. You will use the same interfaces with limited permissions. Enough to do your job and prove it's been done well. This will not launch soon, and we are looking into third part integrations such as JumpTech also looking at you, for ensuring complete setup on our network in few easy steps. 

### Owner Operators

You want analytics, you need to prove every penny. The basics for your books will come when we release 1.0. Anything we develop after that will assume people don't want to export to a CSV to get basic numbers, but we will also assume you might want to integrate with something like Tableau, we'll try to make this accessible while still keeping with advanced data patterns.

### BMS operators

This speaks for itself. This will be pivotal in making not only lives easier, but data accessible to real estate in every form. More details as this becomes a priority. Looking at you Honeywell, we're ready to get together and build an integration that extends past OCPI to have a comprehensive look. Reach out to us, and we'll work together to make this possible for every charger and every brand and every network.

### Fleet operators

As you probably took note, we're thinking about you too. The cost of doing business needs to be in resources, not resource management. This is something we will take into account as soon as we get off the ground. If you'd like to be a development partner to help us prioritize such features, now we're looking at you FedEx, let us know.

> Warranties: How are the managed today? This will be something we intend to address so not only can owner operators take advantage of their warranties when necessary but also allow users to understand the quality of expectation to maintain "at the plug". Little things like knowing the charger install date, though not something we expect universal knowledge on, can contribute to a better educated customer in turn setting their expectations appropriately in everything from supported OCPP protocols and what that means in clear features all the way to knowing if their newer vehicle can even charge on it. This is not high on our priority list, just like anything else, if you'd like to help us accelerate this development let us know, we open to helping.


## **Lastly... this will be Free!**
... that's it, no catch or rules. Just suggestions.

Any exchange of money for goods(power, etc) will exclusively be between the host ( power distributor, usually a property owner ) and the consumer ( usually an EV, but boats and heavy equipment are not excluded ). At first we will be implementing [Helcim](https://www.helcim.com/) to make that transaction possible and clean while leaving us to never touch the money and remittence happening immediately so site hosts can keep their books in balance without waiting from some promise of a network.

This project is open to all in any state. It's highly recommended that you don't fork this though because it will move forward and updated and would benefit from direct contributions instead of forks. However, there may be cases where it's necessary and still totally okay, just properly prepare the upstream and you should still be okay to bring in updates.
