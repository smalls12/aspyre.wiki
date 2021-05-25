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

# May 23, 2021

couldn't decide what to work on so I tried making another example that I could use to measure the
performance of the library in hopes to compare against pyre.

this allowed me to find more issues revolving around shut down of the library.
need to take care of all the asyncio tasks that they know when they should be closing.
I also wanted to ensure that any exceptions that are happening in these tasks are bubbled
up.

worth noting that with asyncio, and asio in general, without threads you don't have data races but
you can have order of operations problems.

I had to fix an issue where the user facing zmq sockets need to be closed at the end otherwise if
you try to send on them they seem to just block.

the stress test app also allowed me to uncover the timing issues inherent with the ZRE protocol. even
though the library is up and running, the library still needs to wait for beacons. if you try and
start shouting at peer groups before the library knows of any peers you'll just get errors.

similarly on shutdown, when a peer closes, it will send an EXIT beacon and a LEAVE message. the receiver
could get either of those messages first.

if EXIT is first then the peer is removed, then when the LEAVE message is processed, there is no peer
to be found.

May 24, 2021

Again working on more examples as that leads me into new issues and explorations into the code.

I discovered that when a node is stopped, it is not cleaned up fully until python's pseudo garbage collection
when eventually some final cleanup occurs.

When the cleanup occurs, the peer groups are cleaned up, and all the dealer sockets are then closed. In pyre, they
were not disconnected first, which I have added.

But in some cases, the disconnect will not work at this point because the underlying socket has already been removed.

It makes more sense when a node is stopped, to perform all cleanup at that point.