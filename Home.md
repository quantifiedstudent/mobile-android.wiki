This page serves as the home page for the wiki and shows the context, conclusion and sources of the research.


# Context

Quantified Student (QS for short) Watch is a component of the Quantified Student system. The project
is intended on the one hand to collect physical data from a student using smartwatches and on the
other hand to provide performance insights to a student, generated from that collected data.

To achieve said goal, it is required to have proper communication with a compatible smartwatch.
This communication may be used to gather, among other things, stress and fitness data from students.

This wiki contains, among other things, the results of the reverse engineering process of the Huawei Band 6 and the Huawei Health mobile application, which consists of the Huawei Link protocol v2.

# Contents

1. [Home](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Home)
2. [Bluetooth GATT](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Bluetooth-GATT)
3. [Huawei Link protocol v2](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Huawei-Link-protocol-v2)
    1. [Services and commands](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Huawei-Link-protocol-v2#services-and-commands)
    2. [Packet structure](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Huawei-Link-protocol-v2#packet-structure)
    3. [Device config](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Huawei-Link-protocol-v2#device-config)


# Conclusion

This document contributes to the development of the Quantified Student Watch project by informing the team at
Quantified Student about Bluetooth GATT and the Huawei Link protocol to communicate with and compatible Huawei peripheral.

This document can also be used to analyze different smartwatches, because it is likely that
this exact protocol or a similar version of it is used in several other smartwatches.

# Advice

The elaboration of the Huawei Link protocol shows that controllable communication with Huawei peripherals is possible. Thus, the current advice is to continue by exploring the Huawei protocol. This consists of finding out which services and commands exist, most importantly the heartrate and stress metrics. To help in this effort, please refer to the [device config service (1)](https://github.com/quantified-student/smartwatch-mobile-android/wiki/Huawei-Link-protocol-v2#device-config), command 2 and 3.

# Sources

- Introduction to Bluetooth Low Energy. (2014, March 20). Adafruit Learning System. Retrieved March 15, 2022, from https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt
- Specifications. (n.d.). Bluetooth® Technology Website. Retrieved March 15, 2022, from https://www.bluetooth.com/specifications/
- Wikipedia contributors. (2022, March 2). Cyclic redundancy check. Wikipedia. Retrieved March 15, 2022, from https://en.wikipedia.org/wiki/Cyclic_redundancy_check
- Wikipedia contributors. (2022b, March 15). Checksum. Wikipedia. Retrieved March 15, 2022, from https://en.wikipedia.org/wiki/Checksum
- Wikipedia contributors. (2022c, March 20). HMAC. Wikipedia. Retrieved March 21, 2022, from https://en.wikipedia.org/w/index.php?title=HMAC&redirect=no
- Z. (n.d.). GitHub - quantified-student/smartwatch-mobile-android. GitHub. Retrieved March 21, 2022, from https://github.com/quantified-student/smartwatch-mobile-android/
- Z. (n.d.). GitHub - zyv/huawei-lpv2: A pure Python implementation of Huawei BLE Link Protocol v2. GitHub. Retrieved March 15, 2022, from https://github.com/zyv/huawei-lpv2/