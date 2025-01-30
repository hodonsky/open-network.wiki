# Starting with Alpine

## Intro

We will need a way to test the OCPP (1.6J & 2.0.1), DR, SmartCharging and other "Spec" requests and responses that go through the OCPP services (WSS). As I mentioned there's no good application layer, so we're on that. See part 4 for that. However we still need a way to spin up one or more chargers. So the application layer should load up in a container so we can test many networks of chargers and simulate some traffic for many reasons and at scale one of the more important things will become load, so we need a real deployable EVSE Simulator. The simple answer seems to be just load up an Ubuntu build and start nodejs and setup some access to the device tree. Easy peasy... But that's a huge drain on resources and at the edge, it's very likely those resources will be "minimum requirements to run". Starting down that line of reasoning though gave us some insight. With that in mind we're starting our own alpine build... Now not only can you deploy many containers in a local, dev, stg, qa or whatever environment, but you can do it directly to a set of linux supporting hardware.

## Dynamic Minimum Hardware Requirements

Now we can make the target for minimum hardware requirements just the needs of Alpine and memory for any main board, or slave board peripherals. Besides comms we need control over relays, meters, HMIs, etc. The total required footprint will depend on dependency injection related to hardware. After we get to a deploy state, we'll make a calculator for everything from the compute requirements to the power requirements. We understand that Energy-Star efficiency is a large requirement in the US at least. Upon request and consideration we will prioritize things like exposing application layer controls such as: duty cycles on comms, HMI Sleeps and Wakes, Service cache and queue, Bulk data... etc.

## The Core

We expect you will want to extend this package. We haven't completed the strategy for that yet. Shoot us a note if you've got ideas or want to take this on. Here's where the core build is at:

### Core Packages

| Package        | Use Case                                              | Size        |
|:---------------|:------------------------------------------------------|------------:|
| build-base     | Compiling native modules and UI libraries             | ~10 MB      |
| chrony         | Clock management                                      | ~1 MB       |
| curl           | TCP Interactions                                      | ~1 MB       |
| git            | Git                                                   | ~5 MB       |
| icu-libs       | Internationalization, Unicode and string manipulation | ~30 MB      |
| libusb         | Communicating with peripherals via NodeJS             | ~100 KB     |
| linux-headers  | Low level UI driver support                           | ~2 MB       |
| make           | Kernel Modules & node-gyp                             | ~100 KB     |
| nodejs         | Application execution                                 | ~50 MB      |
| openrc         | Wireless Credential setup and storage                 | ~1 MB       |
| sudo           | Root administrative layer                             | ~100 KB     |
| tzdata         | Time zones in apps and logs                           | ~1.5 MB     |
| udev           | Detecting peripherals                                 | ~1 MB       |
| wireless-tools | managing wifi connections ( Application Layer )       | ~200 KB     |
|                |                                                       |             |
| **Total Size** |                                                       | **~103 MB** |

### RaspberryPi Specific Packages

| Package        | Use Case                                              | Size      |
|:---------------|:------------------------------------------------------|----------:|
| raspberrypi    | Pi hardware support                                   | ~5 MB     |
| wiringpi       | Pi giving NodeJS access to the GPIO pins              | ~1 MB     |
|                |                                                       |           |
| **Total Size** |                                                       | **~6 MB** |

