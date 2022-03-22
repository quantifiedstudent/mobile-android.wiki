# Bluetooth GATT

Most smartwatches, including the Huawei smartwatches, communicate over Bluetooth Low Energy (also known as BTLE).
GATT is an acronym for the `Generic ATTribute Profile`, and it defines the way that two Bluetooth Low Energy devices transfer data back and forth using concepts called Services and Characteristics.
Bluetooth Low Energy is independent of classic Bluetooth and has no compatibility, but BR/EDR and LE can coexist.

## Profiles

A profile doesn't exist on the BLE device itself, it's simply a pre-defined collection of [services](#services) that has been compiled by either the Bluetooth SIG or by the device designers.
Take for example a Heart Rate Profile, it combines the Heart Rate Service and the Device Information Service.

The complete list of officially adopted GATT-based profiles can be seen on the [Specifications and Test Documents List](https://www.bluetooth.com/specifications/specs/) page of the [Bluetooth specifications](https://www.bluetooth.com/specifications/).

## Services

Services are used to break data up into logical entities and contain specific chunks of data called characteristics.
A service can have one or more characteristics, and each service distinguishes itself from other services through a unique numeric ID called a UUID, which can be either 16-bit (for officially adopted BLE Services) or 128-bit (for custom services).

If you look at the Heart Rate Service, for example, we can see that this officially adopted service has a 16-bit UUID of 0x180D, and contains up to 3 characteristic, though only the first one is mandatory: _Heart Rate Measurement, Body Sensor Location and Heart Rate Control Point_.

A full list of officially adopted BLE services can be seen on the [Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/) page of the [Bluetooth specifications](https://www.bluetooth.com/specifications/).

## Characteristics

Characteristics are pieces of data that relate to a particular internal state of the device or perhaps some state of the environment that the device can measure using a sensor.
The current battery level is an example of internal state data, whereas the ambient temperature could perhaps be measured by a sensor.