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

# The Build

The concept is simple:

Allow a new hardware OEM to operate an EVSE with a NodeJS - on supporting OS or chip - application with only as much code as follows to get a charger to be able to initiate a charge session. Now this is a slight oversimplification, but our firm belief is it should operate this way. As the complexity of the charger evolves so should the implementation and configuration.

```javascript
import { EVSE, EVSEConnector } from "@ho2life/EVSE"

new EVSE({
  connectors: new EVSEConnector({
                type: "CCS",
                powerType: "DC"
              })
})
```

If you're looking for a more comprehensive API checkout the [Setup Guide](https://github.com/hodonsky/evse-resources/tree/master/evse/node-app) or SwaggerDocs(coming soon).