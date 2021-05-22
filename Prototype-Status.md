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
so that they can be received by the user.