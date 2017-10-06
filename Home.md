Welcome to the Sandpolis wiki!

## The Basics
You may be familiar with other remote control tools which allow you to keep track of many different computers from a single application. To use these tools, typically you install a "stub" application on the computer you wish to monitor and direct that stub to connect back to the main application running on your computer. There are some disadvantages to this approach:

- Your computer may not always be on to accept new information from clients
- Your computer may not have a stable IP address
- This architecture does not scale efficiently as the number of clients increase

To address these inconviences, Sandpolis uses a client-server-viewer model. Rather than connecting clients directly to viewers (you), a mediating server allows clients and viewers to interact.

![alt text](image/architecture.png "Network Architecture")

In this architecture, viewers can come and go without affecting the rest of the network.  This means that most messages between clients and viewers are routed through the server first. (The only exception is for high-volume messages like remote desktop streams or file transfer streams. In this case, the server automatically coordinates a direct UDP "connection" between the two nodes).