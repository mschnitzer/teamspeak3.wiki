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

#### flags (Array)
The flags of this channel. The return value is an Array containing symbols.

#### codec (Integer)
The codec of that channel. Use method `#codec_name` on a `TeamSpeak3::Channel` reference in order to receive the codec name.

#### codec_quality (Integer)
The quality of the voice codec ranging from 0 (bad) to 10 (very good). The default is 6. The higher the quality number, the more bandwith will be used.

#### needed_talk_power (Integer)
The talk power a client needs to have to speak.

#### icon_id (Integer)
The id of the icon that is used for that channel.

#### total_clients_family (Integer)
- no documentation available

#### max_clients (Integer)
The maximum amount of clients that can join this channel.

#### max_family_clients (Integer)
- no documentation available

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

#### default? (Bool)
Checks whether this is the default channel or not. The method internally checks for the flag `:default` to be present.

#### flag?(flag) (Bool)
Checks if the channel has a specific flag. The argument can be a String or a Symbol.

Example:
```ruby
if channel.flag?(:permanent)
  puts "This is a permanent channel. To check for a hardcoded value, better use the existing methods like #permanent?"
end
```

#### password? (Bool)
Checks whether the channel has a password or not. The method internally checks for the flag `:password` to be present.

#### permanent? (Bool)
Checks whether this is a permanent channel or not. The method internally checks for the flag `:permanent` to be present.

#### semi_permanent? (Bool)
Checks whether this is a semi-permanent channel or not. The method internally checks for the flag `:semi_permanent` to be present.

#### send_message(message) (Bool)
Sends a message to this channel. All clients in that channel can see this message. The method returns true on success. If there was an error while executing this command, the function will raise an `TeamSpeak3::Exceptions::CommandExecutionFailed` exception.

Example:
```ruby
channel.send_message("Hey clients in channel [b]#{channel.name}[/b]!")
```