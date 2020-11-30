We could set up a client/server arrangement using the "sockets" network
interface, so one program listens to a port on one Pi and another one connects
to that port and sends a message.

Overview:

`raspi1` has IP `192.168.1.31`. It runs a Python program that listens on socket
number `31415` for recognised messages.

`raspi2` has IP `192.168.1.32`. It runs a Python program that does stuff, and opens a
connection to socket `31415` on `192.168.1.31` (AKA `raspi1`), sends a message and
closes the socket. We can also make it wait for a response.

We chose `31415` as an example, as it isn't in the "privileged" range of sockets
(`0`-`1023`), like `22` for SSH, 80 for HTTP etc.