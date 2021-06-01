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

couldn't decide what to work on so I tried making another example that I could use to measure the<br>
performance of the library in hopes to compare against pyre.<br>

this allowed me to find more issues revolving around shut down of the library.<br>
need to take care of all the asyncio tasks that they know when they should be closing.<br>
I also wanted to ensure that any exceptions that are happening in these tasks are bubbled<br>
up.<br>

worth noting that with asyncio, and asio in general, without threads you don't have data races but<br>
you can have order of operations problems.<br>

I had to fix an issue where the user facing zmq sockets need to be closed at the end otherwise if<br>
you try to send on them they seem to just block.<br>

the stress test app also allowed me to uncover the timing issues inherent with the ZRE protocol. even<br>
though the library is up and running, the library still needs to wait for beacons. if you try and<br>
start shouting at peer groups before the library knows of any peers you'll just get errors.<br>

similarly on shutdown, when a peer closes, it will send an EXIT beacon and a LEAVE message. the receiver<br>
could get either of those messages first.<br>

if EXIT is first then the peer is removed, then when the LEAVE message is processed, there is no peer<br>
to be found.<br>

# May 24, 2021

Again working on more examples as that leads me into new issues and explorations into the code.<br>

I discovered that when a node is stopped, it is not cleaned up fully until python's pseudo garbage collection<br>
when eventually some final cleanup occurs.<br>

When the cleanup occurs, the peer groups are cleaned up, and all the dealer sockets are then closed. In pyre, they<br>
were not disconnected first, which I have added.<br>

But in some cases, the disconnect will not work at this point because the underlying socket has already been removed.<br>

It makes more sense when a node is stopped, to perform all cleanup at that point.<br>

# May 25, 2021

I compiled a simple zyre app in C to see how aspyre would handle connecting to a peer using a different implementation. It<br>
worked for the most part and I discovered a problem in aspyre where it was not awaiting sending PING_OK messages.<br>

I also found an issue in zyre where it was not using the beacons from aspyre to indicate that that peer was still running, thus<br>
causing PING messages to be sent to the aspyre client.<br>

# May 26, 2021

pyre does not allow for specifying an interface to send beacons on.<br>
when the beacon is started, it will just find the first available NIC that could be used.<br>
loopback was excluded in this search.<br>
if no interface satisfied the requirements, then loopback was used.<br>

in aspyre you can now select the interface.<br>
if that NIC cannot be found then the first NIC to satisfy ths requirements will run the beacon, including the loopback.<br>

otherwise an exception will be raised.<br>

# May 29, 2021

took quite a bit of time but I ended up redesigning the class layouts quite a bit.

the code base wasn't very maintainable in its current form due to the monolithic design.

the code base now should be more maintainable, readable and extendable.

# May 31, 2021

checked in the first commit for encrpted zyre protocol.

the curve protocol seems pretty simple in that you can generate keys pretty easily and the
client keys do not seem to rely on the server keys at all.

the protocol within aspyre can be realized by providing the paths to the public keys and private
keys for consumption by pyzmq.

the public keys seem to be 40 bytes along, but the zre protocol states 32 bytes.

there is also an interesting race condition in the protocol's design.

a node requires a beacon in order to learn the server's public key, however a
HELLO message can come in over the node's router socket prior to receiving a beacon
from the node that send the hello.

in order to handle this HELLO message we need to be able to create a peer but do not
connect.