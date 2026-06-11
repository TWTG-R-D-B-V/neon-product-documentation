# LoRa Communication

In this folder, all documentation and scripts related to LoRa communication of the Steam Trap Sensor can be found.

In case you have any technical questions, or an issue to report please use the https://twtg.io/servicedesk.

## Overview table

This table gives an overview of the variants and versions.
The device identifier (DS-xx-xx-xx) can be found on the device label.
The production batch can be found in the serial number (LD 01 20 **AA** 00001).

|                                                 | DS-LD-02-00 with DS-SX-02-00 from production batch AA |
| ----------------------------------------------- | ------------------------------------------------------ | 
| Protocol version| [1](./Protocol%20v1/) |
| NEON Configurator                               | [link](https://neon-configurator.twtg.io/neon/sts/v1.0/)  |
| LoRaWAN MAC (Layer-2) specification             | 1.0.4 |
| LoRaWAN regional parameters (PHY) specification | RP2-1.0.3 |
| LoRaWAN class                                   | A and B |
| ISM bands                                       | EU868, US915, AS923, AU915, IN865, KR920 |
| Rapid Network Acquisition (US915/ AU915)        | Yes |
| Default subband (US915/ AU915)                  | NA / Rapid Network Acquisition |

## Protocol version

The communication protocol depends on the device version and firmware version.

## Online configurator

The device is configurable over LoRaWAN.
To help generate a configuration, our NEON Configurator can be used.
This configurator is an online form with all possible settings within their allowed ranges.
After tailoring the settings to your application you can then generate a LoRaWAN message to be sent via your network server.

## Conversion

The Steam Trap Sensor communicates over LoRaWAN using a binary protocol.
Usually, the binary protocol is converted at the LoRa network server to an easier-to-handle format: JSON.

- encoding: from JSON to a binary string for the Steam Trap Sensor
- decoding: from a binary string from the Steam Trap Sensor to JSON

### Encoder / decoder

Each folder contains the respective Javascript files which can help with the conversion in, for example, the LoRa network server.

The codec script names are postfixed with the version information:

    [type]-[format]-[rev].js

- **type**: the sensor type and protocol version abbreviation
- **format**: script in plain or minified format
- **rev**: the revision number of improvements of the scripts
