# May 20, 2021

pyre is a native python implementation of the zyre protocol<br>
https://rfc.zeromq.org/spec/20/<br>
https://rfc.zeromq.org/spec/36/<br>
https://rfc.zeromq.org/spec/43/<br>

pyre itself hasn't been updated in over a year.<br>
it is only implementing the now deprecated version of zyre.<br>

pyre uses pyzmq which are python bindings for zmq.<br>
pyzmq has ayncio support.<br>

zyre is a good candidate for asyncio as it manages alot of sockets<br>

zactor is used in pyre to manage the communication between the different layers<br>
of pyre.

zactor would be replaced with asyncio as it can multiplex the different layers of zyre.<br>

these layers include:<br>
1. the zyre beacon, sending multicast packets periodically
2. receiving zyre beacons from other nodes
3. reaping zyre nodes that have left
4. user commands ( "WHISPER", "SHOUT", etc )

# May 22, 2021

on shutdown, pyre will attempt to send a special beacon to indicate that it is exiting.<br>

based on inspection, it looks like that beacon was not guaranteed to be sent as the<br>
transmit message would be changed, then a small sleep, where it was assumed the beacon would<br>
be sent from a separate thread.

this has changed in aspyre where the beacon is specifically requested to be send.