# Some examples of Siptrackweb actions

Devices can have subdevices like ports or PDUs, which in turn can be connected to other devices like Switches. This goes as deep as you want it. 

![Device view](https://i.imgur.com/aBPjWe8.png)

Devices also have an unlimited number of attributes, important ones are shown in the device summary but others can still be used by the API.

![Device attributes](https://i.imgur.com/A4sCVkg.png)

Passwords are tied to keys, a user must connect a password key to see passwords created with that key. 

![Passwords view](https://i.imgur.com/UZCHeYU.png)

Racks are just another device but are visually represented as HTML tables. Rack units are subdevices to a rack and devices like servers, switches are connected to the rack units to take up more than one unit of space. 

Blade chassis not supported as of writing. 

![Rack view](https://i.imgur.com/rvvgrIh.png)

Network trees are created automatically when adding IP-addresses to devices. They can also be grouped by subnet using CIDR suffixes. As an aside; siptrack was created by the same author as [sipcalc](http://www.routemeister.net/projects/sipcalc/).

![](https://i.imgur.com/bQkWm0L.png)