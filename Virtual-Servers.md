TeamSpeak 3 allows you to create virtual servers on one TeamSpeak 3 server instance. With the default TeamSpeak 3 license, it's only possible to have one virtual server (with 32 slots) at all. See the official [licensing page](http://www.teamspeak.com/en/licensing.html) for more information.

## Class: TeamSpeak3::VirtualServer

The `TeamSpeak3::VirtualServer` class represents one virtual server.

### Variables that can be accessed
#### server (TeamSpeak3::Server)
Contains a reference to the `TeamSpeak3::Server` class.

#### id (Integer)
The id of this virtual server.

#### name (String)
Name of this virtual server. e.g.: `TeamSpeak ]I[ Server` (which is the default of a new server)

#### port (Integer)
The port to connect.

#### status (Symbol)
Can be `online` or `offline` - depending on the status.

#### clients_online (Integer)
Number of connected clients.

#### query_clients_online (Integer)
Same as for `clients_online` but only counts the query clients.

#### slots (Integer)
The maximum slots that can be used by users.

#### uptime (Time)
A `Time` object representing the uptime of this server.

#### autostart (Bool)
`true/false` depending on the `autostart` value of this server.

#### uid (String)
The unique identifier of this server.

### Methods
#### #channels (Array)

An array of all channels on this virtual server. A channel is an instance of `TeamSpeak3::Channel` ([see documentation](https://github.com/mschnitzer/teamspeak3/wiki/Channels)).

Example:
```ruby
server = TeamSpeak3::Server.new('127.0.0.1', 10011)
server.connect
server.login 'serveradmin', 'password'

virtual_servers = server.virtual_servers
puts virtual_servers[0].channels
```

#### #send_message(message) (Bool)

Sends a message to this virtual server instance. The message can be seen by every user connected to that server.

Example:
```ruby
server = TeamSpeak3::Server.new('127.0.0.1', 10011)
server.connect
server.login 'serveradmin', 'password'

virtual_servers = server.virtual_servers
virtual_servers[0].send_message('Hey Users!')
```