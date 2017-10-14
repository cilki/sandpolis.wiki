# Table of Contents
1. [Overview](#1-overview)
2. [How Permissions Work](#2-how-permissions-work)
3. [Authentication Groups and Permissions](#3-authentication-groups-and-permissions)

## 1 Overview
Since multiple viewers can connect to a particular server at the same time, it's nice to have a robust permissions system. In most cases, a single admin viewer is sufficient for managing Sandpolis. Some advanced use cases require multiple users, which are feasible thanks to the permissions system. 

#### 2 How Permissions Work
The user permissions system is similar to the MySQL permissions system. Permissions are "granted" to users by the admin upon user creation. These permissions dictate what a user can do on the server. New users have no permissions by default and therefore can do essentially nothing on the server.

| Permission | Description |
|------------|-------------|
| server.generate | Rights to use the generator |
| server.fs.read | Read access to the server's filesystem |
| server.fs.write | Write access to the server's filesystem |
| server.users.view | Right to view usernames and permissions of all other users |
| server.users.create | Right to create new users (of lesser or equal permissions) |
| server.state.stop | Right to stop the server |
| server.state.shutdown | Right to shutdown the server |
| server.state.restart | Right to restart the server |
| server.net.view | Right to open the network control panel |
| server.net.create_listener | Right to create a new listener on the server |
| server.auth.create_group | Right to create a new authentication group on the server |
| client.fs.read | Read access to the client's filesystem |
| client.fs.write | Write access to the client's filesystem |
| client.state.shutdown | Right to shutdown the client |
| client.state.restart | Right to restart the client |

#### 3 Authentication Groups and Permissions
Authentication groups serve two purposes:
- to ensure clients connect to the correct server
- to partition clients so permissions can be easily enforced

Since clients are dynamic, enforcing `client.*` permissions is more complicated than enforcing `server.*` permissions. This is because the subject of a `client.*` permission varies with context while a `server.*` permission always refers to the only server in the network.  

To solve this problem, authentication groups...