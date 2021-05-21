blogging my rationale

May 20, 2021
pyre is a native python implementation of the zyre protocol
https://rfc.zeromq.org/spec/20/
https://rfc.zeromq.org/spec/36/
https://rfc.zeromq.org/spec/43/

pyre itself hasn't been updated in over a year.
it is only implementing the now deprecated version of zyre.

pyre uses pyzmq which are python bindings for zmq.
pyzmq has ayncio support.

zyre is a good candidate for asyncio as it manages alot of sockets

zactor is used in pyre to manage the communication between the different layers
of pyre.

zactor would be replaced with asyncio as it can multiplex the different layers of zyre.

these layers include:
the zyre beacon, sending multicast packets periodically
receiving zyre beacons from other nodes
reaping zyre nodes that have left
user commands ( "WHISPER", "SHOUT", etc )