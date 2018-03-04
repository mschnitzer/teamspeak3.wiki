Exceptions of this library are located in the `TeamSpeak3::Exceptions` namespace. All exceptions inherit from `TeamSpeak3::Exceptions::StandardException` which inherits from `Exception`.

## Important: TeamSpeak3::Exceptions::StandardException
As all exceptions inherit from this exception, the following variables and methods will be available in all raised exceptions:

### Accessible variables:
#### message (String)
The error message.

### Methods:
#### #to_s
Content of variable `message`

## TeamSpeak3::Exceptions::CommandExecutionFailed

Will be raised when the TeamSpeak 3 server responds with an error message.

### Accessible variables:
#### error_id
The internal error id from the TeamSpeak 3 server.

#### command
The command that was sent to the server.

## TeamSpeak3::Exceptions::InvalidTarget

Will be raised when an object was passed to `TeamSpeak3::Server#send_message_to` for the `target` parameter.

### Accessible variables:
#### target
The target that has been passed to that function.

## TeamSpeak3::Exceptions::InvalidTargetType

Will be raised when an invalid `target_type` was passed to `TeamSpeak3::Server#send_message_to`.

### Accessible variables:
#### target_type
The target type that has been passed to that function.

## TeamSpeak3::Exceptions::NotConnected

Will be raised when a method gets called that requires an active connection to a TeamSpeak 3 server.