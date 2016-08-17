# Overview
Netloop VPN was designed to be a portable VPN solution that can be used with every platform. `Hotspot to VPN` is a feature that connects a device's hotspot to the VPN interface so that devices connected to the hotspot can also use the VPN on the (hotspot) device.

For instance: if device A has it's hotspot running and also has Netloop VPN running with `Link hotspot to VPN` activated, any other device that connects to device A's hotspot will use the Netloop VPN instance running on device A.

This feature is only available for rooted android devices.

### How to Use
To use this feature, Click `Prepare Hostpot to VPN` and then click `Link hotspot to VPN`. You can then put on your hotspot and connect devices and put on the VPN.

For devices running android Lollipop (5.0.0) or higher, in some cases, you **MUST** put on the hotspot and connect devices before putting on the VPN otherwise you will not be able to connect devices to the hotspot.

### Configuration
An explanation of each configuration option means and how it affects the performance of the `Hotspot to VPN` feature.

### Hotspot Mode
This option only affects users from Android 5.0 upwards. There are only two values this can have: `Safe Mode` and `Beta Mode`. 

Due to the VPN implementation on Android 5.0 and upwards, connecting to a hotspot with VPN running causes the devices connected to it to disconnect every hour.

`Safe Mode` lets you connect to a hotspot using the standard mode of connection and may disconnect every hour

`Beta Mode` lets you use an experimental method to connect to the hotspot. This fixes the limitation on Android 5.0 and greater devices and extends hotspot connection on them indefinitely but it sometimes adversely affects the hotspot on some devices and causes it to stop working unless stock firmware is installed.