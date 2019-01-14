# Economy as distributed system

Imagine an economy that uses coins to keep track of value. Each unit of physical currency has a finite state:
* its value (this is usually marked on the physical representative and does not change)
* its owner.

The global state of this system is equivalent to a ledger that records how much money (purchasing power, command of value) each member of the economy has access to. Every transaction that involves transfer of physical coins between members in the economy is also an update to the global state of the ledger.

Members in the economy can be idealized as finite state machines that makes choices about consumption and production based on the 