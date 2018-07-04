Information
==========

Rather than use Web Requests to fetch the date/time from an API, you can retrieve it directly from the bot to reduce overhead. The hostbot will send a unix timestamp to the map and from there a JASS library will automatically parse it. This will allow map developers to run code depending on the date or time. For example, creating a daily quest system.

**Demo:** [W3HMC.w3x](https://github.com/triggerhappy187/th-ghost/blob/master/maps/W3HMC.w3x)

Integrating
==========

Copy the [DateTime](https://www.hiveworkshop.com/pastebin/a247b488764b3e276101ed1d0419383c16227/) and [HMCDateTime](https://www.hiveworkshop.com/pastebin/bcc06425c76d02c637bcacbc53b88ce316228/) libraries to your map and save it. The library documentation is included with the script.