## Overview

[Aria2](http://aria2.github.io) is a lightweight multi-protocol and multi-source command-line download utility.

If you need the `aria2c` command line tool only, you can use the [synocli-net](https://synocommunity.com/package/synocli-net) package.
To host an aria2 server on DSM, you can install the [aria2 package](https://synocommunity.com/package/aria2).

We also provide a package for [ariang](https://ariang.mayswind.net/) package. This is a modern web frontend making aria2 easier to use. It can be used with any aria2 service, that is reachable from the DSM System it is installen on. 


## Known issues
With aria2 and ariang installed on DSM, ariang could connect to aria2 only with the `WebSocket` protocol. 
The connection with `http` protocol was not possible, neither with `GET` nor `POST` Methods.

This can be caused by aria2 configuration or ariang implementation.

_Please create an issue in [spksrc](https://github.com/SynoCommunity/spksrc/issues) if you have further information, or a solution, regarding the http rpc connection._
