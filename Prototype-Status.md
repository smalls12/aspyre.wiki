# May 20, 2021

The class structure remains the same.<br>
All zactors have been removed, some cleanup remains.<br>

An aspyre node can be started.<br>
Logs show that it can see pyre nodes.<br>
pyre nodes can see the aspyre node.<br>

aspyre can detect when pyre nodes leave.<br>
pyre nodes can detect when aspyre nodes leave.<br>

# May 21, 2021

Added a minimal example to show how aspyre can work.<br>
Cleanup continues as I reorganize where asyncio tasks are executed.<br>

# May 22, 2021

Removed the callback design in favour of a more zeromq solution where the<br>
pyre engine will continuously receive messages and put them onto a zeromq socket<br>
so that they can be received by the user.<br>

# May 25, 2021

I implemented the EVASIVE and SILENT messages into aspyre to align with zyre. These are<br>
useful messages for a client who wants to know the status of it's peers when they<br>
start misbehaving.<br>

I want aspyre to be fully compatible with zyre so I will probably end up implementing the<br>
custom things there into aspyre.<br>

# June 3, 2021

haven't been updating this.

encrypted sockets are working!

still in beta mode, as we need to do alot of testing still

probably will just take a few days working through pylint errors.