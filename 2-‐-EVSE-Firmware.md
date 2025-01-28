# Why EVSE Firmware?

This started as a need for an EVSE Simulator. I scoured the internet and let me assure you, there are some out there. Unfortunately I have to report none of them are in any way comprehensive. Almost none of them support TLS natively, and exactly 0 ( that we found ) support end-to-end  encryption. Why? We don't understand. Every network should have all levels of security and it should be easy. Why is it not easy when we've been securing IOT devices for a generation now with TLS at the very least?

When we got into the mud and we started building out the code, we made some decisions early because we knew every implementation isn't going to be the same for the same reason. The way we scale for commercial might not be the exact tooling everyone needs and their reason for rolling out a charger OR network. This could mean hardware or network features. With a little thinking, we decided on Extensible Dependency Injection as an overall strategy. As we started doing that and building the simulator, we found all we needed was to give it access to the hardware that would almost always be available in a device tree ( with a proper linux implementation ). This means we could take in a file/blob and fake certain hardware as long as that was simulated... soooo why not real hardware? No reason. Now we will have a EVSE "firmware" that allows for direct hardware integration or simulation. This way the same software that runs on device can run your simulator. Now there should be no room for error between development and deployment.

Starting with the EVSE allows us to use known resilient OCPP 1.6J and 2.0.1 servers to test against to ensure usability on known good chargers as long as the commands are meeting spec.

## Dependency Injection

Yes the firmware should support any protocol because we're going to be moving data via a transport instead of the EVSE firmware alone. Using the current classes you should be able to extend either an existing base class or the transport class you need to extend the protocol. Now not only can we have different transports within the same EVSE Firmware but we can use multiple transports simultaneously. We will work on tagging priority later, but for now, all messages and responses will go to all OCPP transports. Any file transport ( FTP, or SFTP ) even if there are multiple will receive diagnostics.

So not only does this approach allow for customization of your firmware to meet your specific hardware needs, but you can now as a network, allow for hardware monitoring by hardware hosts with an interest in the device's deployment ( Read old tritium approach ) of the same OCPP messages... Now you'll have to work together if you're going to send them raw logs on their Data Processing Agreements ( Read CCPA, CPRA or GDPR ) but it's all possible now and should all start here.

### Upside vs Downside

The upside is the above, it seems like DI is a great choice to do for an open sourced project; However, that means we need to have the EVSE core setup to use this right? That means we need a map of "used methods" and "implementation guidelines" right? Nah, we're going to use JavaScript's Events to handle this. As you extend the functionality you will have access to that functionality through the events context as it will still be using the EVSE core. This way you can use built in events, or trigger other events in your process and then consume them outside that context by listening through events on the EVSE as events from DI tools should all bubble up to the EVSE. This does still leave the need for a basic events API, but that should be simple enough as our Swagger Docs.

# Hardware emulation

Well, we're working on it... So far we've been using RasberryPi(RPI) with Alpine actually loaded on to the SDCard and booted, and self building it's first run, restarting with the disk saving to itself now and doing regular boot to start the application. This means we can trigger a legitimately built relay. It IS simple. It's not 'easy' per se, as it takes some alignment of code an understanding of abstact tooling expectations, but it's possible and we've run a POC to show it on the RPI. This means we still need to simulate hardware and target with a device tree. I'll update this section when that's complete. That's where we are and our expectations.

# Firmware & Firmware Emulation

The firmware will be hardware production ready by the time we ship, the firmware emulation should be ready as well. This will be essential for us to build a reliable set of OCPP network features as well as the OCPP support for commands that come on behalf of OCPI. 

> NOTE: OCPI's data formats are incomplete and don't allow for extension. This will either need to change or we'll all adopt a new standard. The idea of not being able to add keys to a dictionary to allow for deeper information at different levels is pitiful. Strict adherence to specs in this case should only be required if the spec itself is extensible. This is not the case with OCPI or how it's been implemented to date (Jan 1, 2025 ).

# The Why?

Why build something not for a personal gain? I say "Why not?". Also it gives anyone who contributes a chance to show off, from the Architect to the Jr. Engineer. Mostly "Because we can" is the best answer we have right now.

## The Charger
![Charger Total Alpine Linux Firmware Solution](https://raw.githubusercontent.com/gist/hodonsky/50b6061d89adb2aaa5e235fc15a7f93a/raw/72c6f48234ed0a9acb0525067b6198f4576679a0/EVSE.svg)

We needed a simulator and it evolved into, "Well we're going this far, why not?". Realizing that with a simple linux build that could run NodeJS and read the hardware device tree, we could supply an almost complete solution, if not complete our containerized approach to developing the final solution ( It's easier this way to have multiple chargers and fake scale if it's already in a container ).


## The Application

![EVSE Application](https://raw.githubusercontent.com/gist/hodonsky/c446952971dfc12beacbae3a212f3b8f/raw/b1b61e30a2bbc7fb92eb1b4331d07d2f2af0d502/EVSE_Application.svg)

The EVSE Application right now is based off this Dependency map. Remember, as they are injected they aren't necessary individually.

The concept is simple:

Allow a new hardware OEM to operate an EVSE with a NodeJS - on supporting OS or chip - application with only as much code as follows to get a charger to be able to initiate a charge session. Now this is a slight oversimplification, but our firm belief is it should operate this way. As the complexity of the charger evolves so should the implementation and configuration.

> NOTE: The gray slashes mean it's incomplete or not started. SFTP is almost done, but it's a lot more work than we originally thought and to our own chagrin we didn't know that FTPS and SSH+FTP were different. For clarity we intend to implement SSH+FTP, we can debate why later, but for now this is our intended approach.



### Basic
```js
import { EVSE, EVSEConnector } from "@ho2life/EVSE"

new EVSE({
  connectors: new EVSEConnector({
                type: "CCS",
                powerType: "DC"
              })
})
```

### Basic w/ Transport
```js
import { EVSE, EVSEConnector, Transport } from "@ho2life/EVSE"
import { Transport } from "@ho2life/EVSE/OCPPTransport"

new EVSE({
  connectors: new EVSEConnector({
                type: "CCS",
                powerType: "DC"
              }),
  //default - centralSystemService: { host: "localhost", port: 80, path: "/"}
  transport: new Transport({ events: "BootNotification" })
})
```

### Multiple TLS Transport w/ Queue in Redis
```js

import { EVSE, EVSEConnector, Transport } from "@ho2life/EVSE"
import { Transport } from "@ho2life/EVSE/OCPPTransport"
import { EventQueue } from "@ho2life/EVSE/EventQueue"

new EVSE({
  id          : 0,
  serialNumber: "1o1-2024-1-1",
  connectors  : [
    new EVSEConnector({ id: 1, type: "Type1", powerType: "DC" }),
    new EVSEConnector({ id: 2, type: "CCS", powerType: "DC" })
  ],
  transport   : [
    new Transport({ events: "BootNotification" }),
    new Transport({
      centralSystemService: {
        host: "wss://remote.com", port:443, path:"/evse", protocol: "wss"
        tls: { enabled: true }
      },
      events: [ "BootNotification", "StatusNotification", "TransactionStop"  ]
    }),
    new Transport({
      centralSystemService: {
        host    : process.env.OCPP_HOST,
        port    : process.env.OCPP_PORT,
        path    : process.env.OCPP_PATH,
        protocol: process.env.PROTOCOL,
        tls     : {
          enabled: true,
          cert   :[ readFileSync( "./host.crt", "utf-8" ) ]  
        }
      },
      events: [ "BootNotification", "StatusNotification", "TransactionStop"  ]
    })
  ],
  eventsQueue : new EventQueue({
                            dbType:"redis",
                            host  : "redis://redis.ho2.life",
                            port  : 5432,
                            events : [ "BootNotification", "StatusNotification", "TransactionStop"  ]
                          })
})
```

### Comprehensive Breakdown
```js
import { EVSE, EVSEConnector, Transport } from "@ho2life/EVSE"
import { Transport } from "@ho2life/EVSE/OCPPTransport"
import { EventQueue } from "@ho2life/EVSE/EventQueue"

const bootEvent = "BootNotification"
const actionEvents = [ "StatusNotification", "TransactionStop" ]

const transportOne = new Transport({
  centralSystemService: {
    host:"localhost", port:80, path:"/"
  },
  log: "/tmp/transport-one.log",
  events: bootEvent
})
const transportTwo = new Transport({
  centralSystemService: {
    host:"wss://remote.com", port:443, path:"/evse",
    tls: { enabled: true }
  }
})

const transportThree = new Transport({
  centralSystemService: {
    host, port, path,
    tls: enabled
  },
  events: actionEvents
})
const eventsQueueMemory = new EventQueue({ dbType: "memory" })
const eventsQueueRedis = new EventQueue({
                            dbType:"redis",
                            host: redisHost,
                            port: redisPort,
                            events: actionEvents
                          })
const connectorA = new EVSEConnector({
  id         : 1,
  type       : "CCS",
  powerType  : "DC",
  displayName: "UniqueName1"
})
const connectorB = new EVSEConnector({
  id         : 2,
  type       : "Type1",
  powerType  : "DC",
  displayName: "UniqueName2"
})

const evseOne = new EVSE({
  id          : 1,
  serialNumber: "1o1-2024-1-1",
  transport   : transportOne,
  eventsQueue : eventsQueueMemory,
  connectors  : [ connectorA, connectorB ]
})

const evseTwo = new EVSE({
  id          : 2,
  serialNumber: "1o1-2024-1-2",
  transport   : [ transportOne, transportTwo ],
  eventsQueue : eventsQueueRedis,
  connectors  : [ connectorA, connectorB ]
})

const evseThree = new EVSE({
  id          : 3,
  serialNumber: "1o1-2024-1-3",
  transport   : [
    transportOne,
    transportThree,
    new Transport({
      centralSystemService: {
        host    : process.env.OCPP_HOST,
        port    : process.env.OCPP_PORT,
        path    : process.env.OCPP_PATH,
        protocol: process.env.PROTOCOL,
        tls     : {
          enabled: true,
          cert   : [ readFileSync( process.env.NODE_EXTRA_CA_CERTS, "utf-8" ) ] 
        }
      },
      events: [ bootEvent, ...actionEvents ]
    })
  ],
  eventsQueue : new EventsQueue({
                  type: "sqlite3",
                  events: [ bootEvents, ...actionEvents ]
                }),
  connectors  : [ connectorA, connectorB ]
})
```

If you're looking for a more comprehensive API checkout the [Setup Guide](https://github.com/hodonsky/evse-resources/tree/master/evse/node-app) or SwaggerDocs(coming soon).