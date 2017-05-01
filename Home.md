Welcome to the siptrackweb wiki!

# What is Siptrack?

In short a web based inventory system for devices, IPv4/6 subnets and passwords. 

Siptrack is made up of three components, listed here in order of installation. 

## Siptrack

[Siptrack client lib](https://github.com/sii/siptrack) should be installed first. Also includes a client program called stconnect that can connect you to SSH or RDP sessions using passwords from the Siptrack password store.

## Siptrackd

[Siptrackd API server](https://github.com/sii/siptrackd) is used by stconnect and the web interface. Built around twisted and twisted.web.xmlrpc.

## Siptrackweb

[Siptrackweb interface](https://github.com/sii/siptrackweb) is the standard graphical interface for Siptrackd, written using Django and Bootstrap. 

# What does it look like?

See [this document](https://github.com/sii/siptrackweb/wiki/Screenshots) for some screenshots.

# Want to try it out?

 * [Quick start](https://github.com/sii/siptrackweb/wiki/Quickstart)
 * [Installing personal dev environment](https://github.com/sii/siptrackweb/wiki/Install-personal-dev-environment)