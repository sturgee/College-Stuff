A socket is a method to communicate information to other programs using the standard UNIX file descriptors.

The `socket()` sys call creates an unbound socket in a communication domain and returns a file descriptor while communication can be done using the `send()` / `sendto()` and `recv()` socket calls.

There are largely two types of socket connections:
1. [[Stream Sockets]]
2. [[Datagram Sockets]]