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