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


## Build

---- This should happen before deploy and be a complete tool
* Update for your configuration needs.
  * Using WiFi?: Update ./os-alpine/overlay/etc/wpa_supplicant/wpa_supplicant.conf with SSID & PSK
* Build the image ( See Docs )
* Deploy to media
  * Virtualization: Send to a cloud, repository, or local server. This can be re-used on demand for anything from containerization to process duplication
  * Physical Media: Depends on your media, but it should be bootable hardware for linux compute. I'll get to the CPU requirements when I have time.

## Startup & Process

There are three stages to any Alpine initialization that will end up deployed. This can be done at any point in the deployment process and is probably best set to be configured at End of Line manufacturing. The cool thing is, this can be customized and deployed with automation in a way that will unique any of your chargers to keep them secure.

### Stage 1
#### First Run - Configure Alpine OS
This is setup to take on a configuration that will be abstracted. It will take in any configuration to the OS and System that the EVSE needs to operate.

| Step | Description                      | Command                                                                    |
|:-----|:---------------------------------|:---------------------------------------------------------------------------|
| 1    | Confirm first run                | `[ -f "$MARKER_FILE" ]`                                                    |
| | | |
| 2    | Update with cached packages      | ` apk update `                                                             |
| | | |
| 3    | Add & configure WPA tools        |                                                                            |
| 3.1  | * Add Cached Packages            | `apk add wpa_supplicant openrc`                                            |
| 3.2  | * Update Permissions             | `chmod 600 /wpa_supplicant/wpa_supplicant.conf`                            |
| 3.3  | * Start WPA Supplicant           | `wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf`    |
| 3.4  | * Restart wlan0                  | `ifdown wlan0 && ifup wlan0`                                               |
| | | |
| 4    | Setup Alpine                     |                                                                            |
| 4.1  | * Alpine setup command.          | `setup-alpine -e -f /etc/answerfile`                                       |
| 4.2  | * Update RC with Networking      | `rc-update add wpa_supplicant default && rc-update add networking default` |                                  | | | |
| 5    | Setup Permanent Startup.         | 
| 5.1  | Move Second Run into place       | `cp /etc/firstrun.sh /etc/local.d/secondrun.start`                         |
| 5.2  | Move boot cmdline.txt (RPI Spec) | `cp /media/mmcblk0/cmdline.txt /boot/`                                     |
| 5.3  | Move boot config.txt  (RPI Spec)         | `cp /media/mmcblk0/config.txt /boot/`                              |
| 5.4  | Create Marker File (first run complete)  | `mkdir -p $MARKER_PATH`                                             |
| | | |
| 6    | Reboot | reboot |

### Stage 2
#### First Reboot - Update OS ( WAN Access assumed ) & Setup firmware & OS tooling

Bring up networking
Update and add packages

<table>
  <tr>
    <th>Step</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>7</td>
    <td>
      Fetch the secret password from the API and create the user with that password.
    </td>
  </tr>
  <tr>
    <td></td>
    <td>
     <pre><code>secret=$(curl --silent --cert client-cert.pem \
                       --key client-key.pem \
                       --cacert nginx.cert \
                       -d "serial_number=1-2024-b1-000001" \
                       https://ocpp.ezcharge.com/get-evse-secret) || secret="Abcd1234!"
adduser -D -s /bin/sh evse-user
echo "evse-user:${secret}" | chpasswd</code></pre>
    </td>
  </tr>
  <tr>
    <td>8</td>
    <td>Configure sudoers for evse-user</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>echo "evse-user ALL=(ALL) NOPASSWD: /bin/journalctl, /usr/bin/tail, /bin/grep, /bin/cat, /usr/bin/less" > /etc/sudoers.d/evse-user
chmod 440 /etc/sudoers.d/evse-user</code></pre>
    </td>
  </tr>
  <tr>
    <td>9</td>
    <td>Configure SSH for evse-user and create SSH authorized_keys file if missing</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>mkdir -p /home/evse-user/.ssh
touch /home/evse-user/.ssh/authorized_keys
chown -R evse-user:evse-user /home/evse-user/.ssh
chmod 700 /home/evse-user/.ssh
chmod 600 /home/evse-user/.ssh/authorized_keys</pre></code>
    </td>
  </tr>
  <tr>
    <td>10</td>
    <td>Update SSH configuration</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>echo "PasswordAuthentication yes" >> /etc/ssh/sshd_config
echo "PermitRootLogin no" >> /etc/ssh/sshd_config
echo "AllowUsers evse-user" >> /etc/ssh/sshd_config
echo "PermitUserEnvironment no" >> /etc/ssh/sshd_config</code></pre>
    </td>
  </tr>
  <tr>
    <td>11</td>
    <td>Generate SSH host keys if they don't exist</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>ssh-keygen -A</code></pre>
    </td>
  </tr>
  <tr>
    <td>12</td>
    <td>Create Setup Complete Marker File</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>touch "$MARKER_FILE_2"</code></pre>
    </td>
  </tr>
  <tr>
    <td>13</td>
    <td>Setup Complete - Reboot</td>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre><code>reboot</code></pre>
    </td>
  </tr>
</table>

### Stage 3
#### Standard Operation

| Step | Description                      | Command                    |
|:-----|:---------------------------------|:---------------------------|
| 14   | Confirm setup complete           | `[ -f "$MARKER_FILE_2 " ]` |
| 15   | Start NodeJS Application         | `npm start`                |
