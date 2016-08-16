# Overview
Connection Settings in Netloop VPN gives you control on how HTTP connections made. It lets you set each part of the HTTP header that is sent to the VPN server.

This is only available on the TCP protocol.

## Proxy Settings
This controls the Proxy server feature of Netloop VPN. 

To use proxy, tick the `Use Proxy Server` on the toolbar and put the correct values in `Proxy Host` and `Proxy Port`. Inputting wrong values will cause the VPN not to connect.

## Header Tweaks
`Header Tweaks` lets you modify the different parts of the HTTP header that is sent to the VPN server. 

Use `Choose Tweak Type` to choose the different modes that are available.

### Injection:
This creates a HTTP Header (Injection Header) and sends it to the VPN server before any other request is sent to the VPN server. 

This uses the options below to modify the Injection Header:
* `Reverse Proxy`:
This routes your HTTP requests to the VPN server through a reverse proxy server ([What is a Reverse Proxy?](https://en.wikipedia.org/wiki/Reverse_proxy)).
Activating `Reverse Proxy` overrides the Proxy Server previously set in `Proxy Settings`.
This is only currently available on injection mode. 

* `Injection Method`:
The HTTP Method of the Injection Header.

* `Injection URL`:
The URL of the Injection Header.

* `Injection Host`:
The Host of the Injection Header.

* `Injection Line`:
This represents the newline at the end of the of HTTP headers. The number of Enter keys pressed represents the number of newlines(\r\n) added at the end of the injection header.

### Host Replacement:
In this mode, an header being sent to the VPN Server will have it's host replaced with the host available in `Injection Host`.
* `Injection Host`: Host for the HTTP header being sent to the VPN server.

