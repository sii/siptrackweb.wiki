# Some examples of Siptrackweb actions

Sample device view, shows it being linked to a unit in a rack and having two usernames and passwords tied to it. 

[![Device view](https://i.imgur.com/aBPjWe8.png)](https://i.imgur.com/aBPjWe8.png)

Most objects in siptrack have an unlimited number of attributes, important ones are shown in the summary but others can still be used by the API.

[![Device attributes](https://i.imgur.com/A4sCVkg.png)](https://i.imgur.com/A4sCVkg.png)

Racks are just another device but are visually represented as HTML tables. Rack units are subdevices to a rack and devices like servers, switches are connected to the rack units to take up more than one unit of space. 

Blade units part of a chassis are not shown in the table as of writing, they are only seen as device links, or subdevices, in the device view.

[![Rack view](https://i.imgur.com/rvvgrIh.png)](https://i.imgur.com/rvvgrIh.png)

Passwords are tied to keys, a user must connect a password key to see passwords created with that key. 

[![Passwords view](https://i.imgur.com/UZCHeYU.png)](https://i.imgur.com/UZCHeYU.png)

Network trees are created automatically when adding IP-addresses to devices. They can also be grouped by subnet using CIDR suffixes. As an aside; siptrack was created by the same author as [sipcalc](http://www.routemeister.net/projects/sipcalc/).

[![](https://i.imgur.com/bQkWm0L.png)](https://i.imgur.com/bQkWm0L.png)