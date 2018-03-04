## Class: TeamSpeak3::Channel

This class represents one single channel of a [virtual server](https://github.com/mschnitzer/teamspeak3/wiki/Virtual-Servers).

### Variables that can be accessed

#### virtual_server (TeamSpeak3::VirtualServer)
A reference to the virtual server that is owning this channel.

#### id (Integer)
The channel id in the database of the TeamSpeak 3 server instance.

#### pid (Integer)
The pid of this channel. We don't really know what the `pid` is.

#### name (String)
The name of the channel.

#### order (Integer)
The order of this channel.

#### total_clients (Integer)
The number of clients in that channel.

#### needed_subscribe_power (Integer)
The permission power that is required by a client to subscribe to that channel.

#### topic (String)
The channel's topic.

#### codec (Integer)
The codec of that channel. Use method `#codec_name` on a `TeamSpeak3::Channel` reference in order to receive the codec name.

### Methods

#### #codec_name (String)
Returns the name of the current channel codec.

Here's a list of all available codecs:

| ID | Name |
| -- | ---- |
| 0  | Speex Narrowband |
| 1  | Speex Wideband|
| 2  | Speex Ultra-Wideband |
| 3  | CELT Mono |
| 4  | Opus Voice |
| 5  | Opus Music |