## Heartbeats
We are two using heartbeats. The firs tone is the `ACK` heartbeat, that the client sends to the server periodically and gets in response, and the other is the other is the `HEARTBEAT` heartbeat, that the server itself sends to all clients periodically. These could/should be merged.

### ACK
####Request
```json
{
   "type":"ack"
}
```

#### Response
```json
{
   "type":"ack"
}
```

### HEARTBEAT
#### Request
NONE

#### Response
```
{
   "type":"heartbeat"
}
```

## API Version
Returns the API version that the python daemon implements.
#### Request
```json
{
   "type":"version"
}
```

#### Response
```json
{
   "version":"0.1",
   "type":"version"
}
```

## Check for Drivers
Checks that the necessary drivers are installed on Windows and OS X. Checks that the user has permissions to use the serial ports on Linux.
#### Request
```json
{
   "type":"check_drivers"
}
```

#### Response
```json
{
   "type":"check_drivers",
   "installed":true
}
```

## Install Drivers
Installs drivers on Mac OS X. It should do the same for Windows in the future, although in the current version, those are installed with the application. On Linux, it sets the correct permissions for the user to access the serial ports.

#### Request
```json
{
   "type":"install_drivers"
}
```

#### Response
On success:
```json
{
   "type":"installation_output",
   "success":true
}
```

On failure:
```json
{
   "type":"installation_output",
   "success":false,
   "error":256
}
```

## Flashing
#### Request
```json
{
   "type":"flash",
   "binary":"binary in .hex format",
   "cpu":"atmega328p",
   "ptc":"arduino",
   "prt":"my_port_name",
   "bad":"115200"
}
```
#### Response
```json
{
   "type":"flashing_output",
   "retval":0
}
```
As the name suggests, retval contains the return value of the operation, which is the return value of `avrdude`. Zero means success, and anything but 0 means failure.

## Serial Monitor
The Serial Monitor forwards messages from the serial device to the browser, using a WebSocket. We use a dedicated websocket port (9001) for the serial communication, which allows us to forward the pure data without any additional overhead. To do that, we first send a message on port 9000 to select which port we want to listen to and at what baudate, and then we open a connection to port 9001. On connect, the application starts listening to that port, and forwards any data to the websocket client. Additionally, if it gets any data from the client, it send that data to the serial port. Closing the serial port is as easy as disconnecting from the websocket port 9001.

#### Set Port - Request
```json
{
   "type":"set_serial",
   "port":"serial_port_name",
   "baudrate":9600
}
```
#### Set Port - Response
On Success:
NONE, but will set the serial port that we will use to the one defined
On Error:
```json
{
   "type":"error",
   "message":"You cannot set port while a serial connection is still open"
}
```

## Generic Messages
These are used mostly for debugging and informational purposes. Neither the client nor the server should perform any action based on these.

#### Request
```json
{
   "type":"message",
   "text":"a message"
}
```

#### Response
```json
{
   "type":"message",
   "text":"a message"
}
```
