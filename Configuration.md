# Overview
This page explains each configuration parameter and how it affects the performance of Netloop VPN.
## Choose Protocol:
This option lets you decide which protocol Netloop VPN will use when connecting to the VPN server. Currently, Netloop supports only [TCP protocol] (https://en.wikipedia.org/wiki/Transmission_Control_Protocol) and [UDP protocol] (https://en.wikipedia.org/wiki/User_Datagram_Protocol).

Selecting the `TCP Protocol` allows you to use the `Header Tweaks` feature of Netloop VPN because only TCP supports HTTP. The TCP protocol is much slower than UDP protocol. It is useful if you value connection reliability over network speed.

UDP protocol is much faster than the TCP protocol but not as reliable. Header tweaks and Proxy Server features are not available when using the UDP protocol.

## Server Connect Timeout
The value put here is what determines how long Netloop VPN will try connecting to the VPN server before displaying a timeout error.

Fast networks should set this parameter to a shorter value.

## Notify On Disconnect
This option determines whether your will be notified when the VPN disconnects. This action also gets triggered when you manually disconnect the VPN.

## Auto Connect
This option lets the VPN automatically start connecting to the VPN server whenever there is an active internet connection. The auto-connect will be triggered either over WiFi or Mobile data connection.

## Use Google DNS
This sets Google DNS server as the default DNS queries resolver. This is because a lot of DNS servers used ISPs are not very reliable.

## Packet Transfer Interval
This option determines how fast the VPN client will send packets to the VPN server. The higher the value here, the slower the VPN connection will be

## Maximum Transmission Unit (MTU)
MTU represents the maximum size of packet that can be transferred to the VPN server [See More..](https://en.wikipedia.org/wiki/Maximum_transmission_unit). 

The MTU for Netloop VPN servers is 1420. If your network has lower MTU or a higher MTU, you should adjust this value to match that.
