
## Calvin [module_Calvin]

Online documentation for actors included in the latest release.

### Modules:

[[exception|module_exception]]
: This module provides actors related to exception handling.

[io][module_io]
: This module organizes actors related to input and output.

[json][module_json]
: This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

[media][module_media]
: This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

[misc][module_misc]
: This module organizes actors that cannot easily be categorized.

[net][module_net]
: This module provides actor related to network access.

[sensor][module_sensor]
: Sensor actors, typically not deployable to any platform.

[std][module_std]
: This module organizes actors related to standard operations and is expected to be available anywhere.

[text][module_text]
: This module organizes actors related to text processing.

[time][module_time]
: Actors related to timing.

[web][module_web]
: Actors related to timing.


### Actors:

-

****

## Module: exception [module_exception]

This module provides actors related to exception handling\.

A common case of exception is end\-of\-stream \(EOS\) that indicates that the source cannot produce anymore tokens, e\.g\. when a file reader reaches the end of the file\.
Depending the application, this may or may not indicated that the process has completed execution, on possible scenario is that a file reader will start reading another file after reaching the end of a first file\. It is up to the application developer to decide how to interpret EOS tokens\.

Another common use of EOS tokens is to create lists and dictionaries with varying number of members, see docs for module 'json', in particular 'json\.List' and 'json\.Dict'\.

### Modules:

-

### Actors:

[ExceptionHandler][actor_exception_ExceptionHandler]
: Scan tokens for Exceptions.

[IsEOS][actor_exception_IsEOS]
: Return 'true' if token is EOS-token


****

## Module: io [module_io]

This module organizes actors related to input and output\.

### Modules:

-

### Actors:

[Display][actor_io_Display]
: Control a display

[FileReader][actor_io_FileReader]
: Read a file line by line, and send each line as a token on output port

[FileWriter][actor_io_FileWriter]
: Writes input 'data' to file 'basename' + some counter + '.' + suffix

[GPIOPWM][actor_io_GPIOPWM]
: GPIO pulse width modulation on <pin>.

[GPIOReader][actor_io_GPIOReader]
: Edge triggered GPIO state reader for pin <pin>

[GPIOWriter][actor_io_GPIOWriter]
: Set state of GPIO pin <pin>.

[Log][actor_io_Log]
: Write data to calvin log using specified loglevel.

[Print][actor_io_Print]
: Print tokens to suitable device

[SerialPort][actor_io_SerialPort]
: Read/write data from serial port.

[StandardIn][actor_io_StandardIn]
: Reads from Standard IN, and send each read line as a token on output port

[StandardOut][actor_io_StandardOut]
: Write tokens to standard output


****

## Module: json [module_json]

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

### Modules:

-

### Actors:

[Dict][actor_json_Dict]
: Create a dict

[FromString][actor_json_FromString]
: Transform JSON-formatted string to value

[GetValue][actor_json_GetValue]
: Extract a value from a container using key/index

[Items][actor_json_Items]
: Produce all items from a list as a sequence of tokens.

[List][actor_json_List]
: Create a list.

[SetValue][actor_json_SetValue]
: Modify a container (list or dictionary)

[ToString][actor_json_ToString]
: Transform data to JSON-string


****

## Module: media [module_media]

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

### Modules:

-

### Actors:

[Camera][actor_media_Camera]
: When input trigger goes high fetch image from given device.

[FaceDetect][actor_media_FaceDetect]
: Detect faces in a jpg-image

[ImageRenderer][actor_media_ImageRenderer]
: Render image.

[IPCamera][actor_media_IPCamera]
: When input trigger goes high, fetch image from given device.

[MediaPlayer][actor_media_MediaPlayer]
: Play media file  <mediafile>.


****

## Module: misc [module_misc]

This module organizes actors that cannot easily be categorized\.

### Modules:

-

### Actors:

[ExplicitStateExample][actor_misc_ExplicitStateExample]
: Demonstrate (and test) explicit state handling in actors.

[OPCServer][actor_misc_OPCServer]
: An OPC Server.


****

## Module: net [module_net]

This module provides actor related to network access\.

### Modules:

-

### Actors:

[BasicAuthHeader][actor_net_BasicAuthHeader]
: Generate Basic Authorization header from username/password

[HTTPGet][actor_net_HTTPGet]
: Get contents of URL

[HTTPPost][actor_net_HTTPPost]
: POST data to URL, retrieving reply

[HTTPPut][actor_net_HTTPPut]
: PUT data to URL, retrieving reply

[TCPClient][actor_net_TCPClient]
: Etablish a TCP connection and forward all tokens.

[TCPServer][actor_net_TCPServer]
: Etablish a TCP connection and forward all tokens except EOST on this connection.

[UDPListener][actor_net_UDPListener]
: Listen for UDP messages on a given port.

[UDPSender][actor_net_UDPSender]
: Send all incoming tokens to given address/port over UDP


****

## Module: sensor [module_sensor]

Sensor actors, typically not deployable to any platform\.

### Modules:

-

### Actors:

[Distance][actor_sensor_Distance]
: Measure distance. Takes the frequency of measurements, in Hz, as input.

[RFIDReader][actor_sensor_RFIDReader]
: RFIDReader - read MIFare Classic/ultralight when present, write incoming data to it.

[RotaryEncoder][actor_sensor_RotaryEncoder]
: Read a knob to see which way it turned.

[Temperature][actor_sensor_Temperature]
: Read temperature when told to


****

## Module: std [module_std]

This module organizes actors related to standard operations and is expected to be available anywhere\.

### Modules:

-

### Actors:

[Alternate][actor_std_Alternate]
: Alternating between two streams of tokens

[Alternate3][actor_std_Alternate3]
: Alternating between three streams of tokens

[Bar][actor_std_Bar]
: Someone(TM) should write some documentation for this component.

[ClassicDelay][actor_std_ClassicDelay]
: After first token, pass on token once every 'delay' seconds.

[Compare][actor_std_Compare]
: Perform a OP b where OP is the comparison operator passed as (a string) argument.

[Constant][actor_std_Constant]
: Send predetermined data on output.

[Constantify][actor_std_Constantify]
: Consume a token and produce a constant

[Counter][actor_std_Counter]
: Produce next integer in a sequence 1,2,3,...

[CountTimer][actor_std_CountTimer]
: Produce a counter token on the output every period seconds

[Delay][actor_std_Delay]
: Pass input after a given delay

[Deselect][actor_std_Deselect]
: Route token from 'case_true' or 'case_false' to 'data' port depending on 'select'

[Foo][actor_std_Foo]
: Someone(TM) should write some documentation for this component.

[Identity][actor_std_Identity]
: forward a token unchanged

[Init][actor_std_Init]
: Insert an initial token (data) before passing all others through

[Join][actor_std_Join]
: Join two streams of tokens

[Rap][actor_std_Rap]
: Rap()

[RecTimer][actor_std_RecTimer]
: Pass input after a given delay

[Rip][actor_std_Rip]
: Rip()

[Rup][actor_std_Rup]
: Rup()

[SampleHold][actor_std_SampleHold]
: Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value.

[Select][actor_std_Select]
: Route 'data' token to 'case_true' or 'case_false' port depending on 'select'

[Sequencer][actor_std_Sequencer]
: Interleave incoming tokens with EOS on outport.

[Stringify][actor_std_Stringify]
: Consume a token and stringify its value

[Sum][actor_std_Sum]
: Read a number and compute a cumulative sum

[Switch][actor_std_Switch]
: Switch data paths depending on 'switch'

[Terminator][actor_std_Terminator]
: Acts like a true sink.

[Trigger][actor_std_Trigger]
: Pass on given _data_ every _tick_ seconds

[Void][actor_std_Void]
: Acts like a source but will never generate tokens.


****

## Module: text [module_text]

This module organizes actors related to text processing\.

### Modules:

-

### Actors:

[Format][actor_text_Format]
: Format output according to 'fmt' using dict

[LineJoin][actor_text_LineJoin]
: Join strings into a text token using delimiter 'delim' (defaults to '\n')

[PrefixString][actor_text_PrefixString]
: Prepends <prefix> to input tokens and passes them to ouput port as strings

[RegexMatch][actor_text_RegexMatch]
: Apply the regex supplied as argument to the incoming text.

[WordCount][actor_text_WordCount]
: Count occurances of words in a stream of words.


****

## Module: time [module_time]

Actors related to timing\.

### Modules:

-

### Actors:

[Datetime][actor_time_Datetime]
: Return a dictionary with current date and time.

[Timestamp][actor_time_Timestamp]
: Return the (UTC) time in seconds since Jan 1st 1970


****

## Module: web [module_web]

Actors related to timing\.

### Modules:

-

### Actors:

[OpenWeatherMap][actor_web_OpenWeatherMap]
: Fetch weather data for given city.

[Twitter][actor_web_Twitter]
: Post incoming tokens (text) as twitter status


****

## Actor: exception.ExceptionHandler(replacement=None, replace=False) [actor_exception_ExceptionHandler]

Scan tokens for Exceptions\.
Any non\-exception or EOS is simply passed on\. Exceptions other than EOS are replaced
with an EOS token on the ouput 'token' port unless optional 'replace' argument is true,
in which case 'replacement' argument \(defaults to null\) is produced\.
Any exception \(including EOS\) are produces its reason on the 'status' output port\.

### Inports:

token
: any token


### Outports:

token
: input token or EOS/replacement on exception

status
: reason for any exception tokens encountered (including EOS)


****

## Actor: exception.IsEOS() [actor_exception_IsEOS]

Return 'true' if token is EOS\-token

### Inports:

token
: any token


### Outports:

status
: 'true' if input token is EOS-token, false otherwise


****

## Actor: io.Display() [actor_io_Display]

Control a display

### Inports:

text
: text to display


### Outports:

-

****

## Actor: io.FileReader() [actor_io_FileReader]

Read a file line by line, and send each line as a token on output port

### Inports:

filename
: File to read. If file doesn't exist, an ExceptionToken is produced


### Outports:

out
: Each token is a line of text, or EOSToken.


****

## Actor: io.FileWriter(basename, suffix="") [actor_io_FileWriter]

Writes input 'data' to file 'basename' \+ some counter \+ '\.' \+ suffix
End of stream token changes file

### Inports:

data
: data


### Outports:

-

****

## Actor: io.GPIOPWM(gpio_pin, frequency, dutycycle) [actor_io_GPIOPWM]

GPIO pulse width modulation on \<pin\>\.

### Inports:

dutycycle
: change dutycycle

frequency
: change frequency


### Outports:

-

****

## Actor: io.GPIOReader(gpio_pin, edge, pull) [actor_io_GPIOReader]

Edge triggered GPIO state reader for pin \<pin\>

### Inports:

-

### Outports:

state
: 0/1 when low/high edge detected


****

## Actor: io.GPIOWriter(gpio_pin) [actor_io_GPIOWriter]

Set state of GPIO pin \<pin\>\.

### Inports:

state
: 1/0 for state high/low


### Outports:

-

****

## Actor: io.Log(loglevel) [actor_io_Log]

Write data to calvin log using specified loglevel\.
Supported loglevels: INFO, WARNING, ERROR

### Inports:

data
: data to be logger


### Outports:

-

****

## Actor: io.Print() [actor_io_Print]

Print tokens to suitable device

### Inports:

token
: Any token


### Outports:

-

****

## Actor: io.SerialPort(devicename, baudrate, parity="N", bytesize=8, xonxoff=0, rtscts=0, timeout=0, stopbits=1) [actor_io_SerialPort]

Read/write data from serial port\.

### Inports:

in
: Tokens to write.


### Outports:

out
: Tokens read.


****

## Actor: io.StandardIn() [actor_io_StandardIn]

Reads from Standard IN, and send each read line as a token on output port

### Inports:

-

### Outports:

out
: Each token is a line of text, or EOSToken.


****

## Actor: io.StandardOut(store_tokens=False, quiet=False) [actor_io_StandardOut]

Write tokens to standard output

### Inports:

token
: Any token


### Outports:

-

****

## Actor: json.Dict(n=1) [actor_json_Dict]

Create a dict
Consume 'n' key/value pairs to produce a dictionary, 'n' defaults to 1\.
If 'n' is zero or negative, consume key/value pairs until EOS encountered
on both input ports\. If EOS is only encountered on one port, produce an execption\.

### Inports:

key
: key must be string

value
: can be any token


### Outports:

dict
: dictionary or Exception


****

## Actor: json.FromString(exception_output=None) [actor_json_FromString]

Transform JSON\-formatted string to value
Invalid input will produce an Exception token as output unless another value is supplied
through the optional 'exception\_output' argument\.
N\.B\. Using 'null' for 'exception\_output' will produce an ExceptionToken rather than 'null'\.

### Inports:

string
: JSON-formatted string


### Outports:

data
: data read from input string


****

## Actor: json.GetValue() [actor_json_GetValue]

Extract a value from a container using key/index
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range, or key is not present in dictionary\.

### Inports:

container
: a dictionary, list or a nested mix of them

key
: index (integer), key (string), or a (possibly mixed) list for nested containers


### Outports:

value
: value for the key/index/list


****

## Actor: json.Items() [actor_json_Items]

Produce all items from a list as a sequence of tokens\.
Produce an exception token if data is not a list\.

### Inports:

list
: a list


### Outports:

item
: items of list in order


****

## Actor: json.List(pre_list=None, post_list=None, n=1) [actor_json_List]

Create a list\.
Consumes 'n' tokens  to produce a list, 'n' defaults to 1\. If 'n' is zero or negative,
consumes tokens until EOS encountered \(variable list length\)\.
The optional arguments pre\_list and post\_list are used to prepend and extend the list before
delivering the final list\.
Will produce an ExceptionToken if EOS is encountered when n \> 0, or if an ExceptionToken is
encountered regardless of value of 'n'\.

### Inports:

item
: items to append to list


### Outports:

list
: a list of consumed items


****

## Actor: json.SetValue() [actor_json_SetValue]

Modify a container \(list or dictionary\)
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

container
: a list or dictionary

key
: index (integer), key (string), or a (possibly mixed) list for nested containers

value
: value to set


### Outports:

container
: a modified container


****

## Actor: json.ToString(exception_output=None) [actor_json_ToString]

Transform data to JSON\-string
Exception tokens will produce "null" as output unless another value is supplied
through the optional 'exception\_output' argument\.

### Inports:

data
: any kind of token


### Outports:

string
: JSON-formatted string


****

## Actor: media.Camera(device=0, width=640, height=480) [actor_media_Camera]

When input trigger goes high fetch image from given device\.

### Inports:

trigger
: binary input


### Outports:

image
: generated image


****

## Actor: media.FaceDetect() [actor_media_FaceDetect]

Detect faces in a jpg\-image

### Inports:

image
: Image to analyze


### Outports:

faces
: non-zero if face detected


****

## Actor: media.ImageRenderer(width=640, height=480) [actor_media_ImageRenderer]

Render image\.

### Inports:

image
: image to render


### Outports:

-

****

## Actor: media.IPCamera() [actor_media_IPCamera]

When input trigger goes high, fetch image from given device\.

### Inports:

trigger
: binary input


### Outports:

image
: generated image

status
: 200/404/whatever


****

## Actor: media.MediaPlayer(media_file) [actor_media_MediaPlayer]

Play media file  \<mediafile\>\.

### Inports:

play
: Play <mediafile> when True


### Outports:

-

****

## Actor: misc.ExplicitStateExample() [actor_misc_ExplicitStateExample]

Demonstrate \(and test\) explicit state handling in actors\.
In order to migrate this actor, potentially to non\-python platforms,
we need to explicitly handle set/get state for the custom wrap object\.

### Inports:

token
: any token


### Outports:

token
: a string with input token wrapped in '(((' and ')))'


****

## Actor: misc.OPCServer() [actor_misc_OPCServer]

An OPC Server\.

### Inports:

operation
: struct with variable name, and new value, or omit for read


### Outports:

result
: struct containing current value,


****

## Actor: net.BasicAuthHeader() [actor_net_BasicAuthHeader]

Generate Basic Authorization header from username/password

### Inports:

credential
: JSon with values for "username" and "password"


### Outports:

header
: Authorization header


****

## Actor: net.HTTPGet() [actor_net_HTTPGet]

Get contents of URL

### Inports:

URL
: URL to get

params
: Optional parameters to request as a JSON dictionary

header
: JSON dictionary with headers to include in request


### Outports:

status
: 200/404/whatever

header
: JSON dictionary of incoming headers

data
: body of request


****

## Actor: net.HTTPPost() [actor_net_HTTPPost]

POST data to URL, retrieving reply

### Inports:

URL
: URL to post to

params
: Optional parameters to request as a JSON dictionary

header
: JSON dictionary with headers to include in request

data
: data to send to URL


### Outports:

status
: 200/404/whatever

header
: JSON dictionary of incoming headers

data
: body of request


****

## Actor: net.HTTPPut() [actor_net_HTTPPut]

PUT data to URL, retrieving reply

### Inports:

URL
: URL to get

params
: Optional parameters to request as a JSON dictionary

header
: JSON dictionary with headers to include in request

data
: data to send to URL


### Outports:

status
: 200/404/whatever

header
: JSON dictionary of incoming headers

data
: body of request


****

## Actor: net.TCPClient(delimiter="\r\n", mode="delimiter") [actor_net_TCPClient]

Etablish a TCP connection and forward all tokens\.
Any recevied data on the TCP connection is forwarded according to protocol\.

### Inports:

data_in
: Each received token will be sent out through the TCP connection.

control_in
: Each received token will be sent out through the TCP connection.


### Outports:

data_out
: Data received on the TCP connection will be sent as tokens.


****

## Actor: net.TCPServer(delimiter="\r\n", max_length=8192, mode="line") [actor_net_TCPServer]

Etablish a TCP connection and forward all tokens except EOST on this connection\.
Any recevied data on the TCP connection is forwarded according to either Line mode or Raw mode\.

### Inports:

host
: The host name as a string

port
: The port number

handle
: A handle to the connection for which the data is meant.

token
: Each received token will be sent to the client matching the handle.


### Outports:

handle
: A handle to the connection from which the data was received.

token
: Data received on the TCP connection will be sent as tokens.


****

## Actor: net.UDPListener() [actor_net_UDPListener]

Listen for UDP messages on a given port\.
Control port takes control commands of the form \(uri only applicable for connect\.\)
\{
"command" : "connect"/"disconnect",
"uri": "udp://\<ipv4 address\>:\<port\>"
\}

### Inports:

control_in
: JSON containing host & port to listen to.


### Outports:

data_out
: Data received on the UDP port will be sent as tokens.


****

## Actor: net.UDPSender() [actor_net_UDPSender]

Send all incoming tokens to given address/port over UDP
Control port takes control commands of the form \(uri only applicable for connect\.\)
\{
"command" : "connect"/"disconnect",
"uri": "udp://\<address\>:\<port\>"
\}

### Inports:

data_in
: Each received token will be sent to address set via control port

control_in
: Control port


### Outports:

-

****

## Actor: sensor.Distance(frequency) [actor_sensor_Distance]

Measure distance\. Takes the frequency of measurements, in Hz, as input\.

### Inports:

-

### Outports:

meters
: Measured distance, in meters


****

## Actor: sensor.RFIDReader() [actor_sensor_RFIDReader]

RFIDReader \- read MIFare Classic/ultralight when present, write incoming data to it\.

### Inports:

data
: {"data": <data>}


### Outports:

data
: {"cardno": uid, "data": <data>, "timestamp": <timestamp>}


****

## Actor: sensor.RotaryEncoder() [actor_sensor_RotaryEncoder]

Read a knob to see which way it turned\.

### Inports:

-

### Outports:

direction
: clockwise or anti-clockwise

button
: True if button was pressed


****

## Actor: sensor.Temperature() [actor_sensor_Temperature]

Read temperature when told to

### Inports:

measure
: Triggers a temperature reading


### Outports:

centigrade
: The measured temperature in centigrade


****

## Actor: std.Alternate() [actor_std_Alternate]

Alternating between two streams of tokens

### Inports:

token_1
: first token stream

token_2
: second token stream


### Outports:

token
: resulting token stream


****

## Actor: std.Alternate3() [actor_std_Alternate3]

Alternating between three streams of tokens

### Inports:

token_1
: first token stream

token_2
: second token stream

token_3
: third token stream


### Outports:

token
: resulting token stream


****

## Component: std.Bar() [actor_std_Bar]

Someone\(TM\) should write some documentation for this component\.

### Inports:

in
: 


### Outports:

out
: 

### Requires: 

****

## Actor: std.ClassicDelay(delay=0.1) [actor_std_ClassicDelay]

After first token, pass on token once every 'delay' seconds\.

### Inports:

token
: anything


### Outports:

token
: anything


****

## Actor: std.Compare(op) [actor_std_Compare]

Perform a OP b where OP is the comparison operator passed as \(a string\) argument\.
Allowed values for OP are:
=, \<, \>, \<=, \>=, \!=

### Inports:

a
: a token

b
: a token


### Outports:

result
: true or false according to result of 'a' OP 'b'


****

## Actor: std.Constant(data, dump=False, n=1) [actor_std_Constant]

Send predetermined data on output\.

### Inports:

-

### Outports:

token
: Some data


****

## Actor: std.Constantify(constant) [actor_std_Constantify]

Consume a token and produce a constant

### Inports:

in
: 


### Outports:

out
: 


****

## Actor: std.Counter() [actor_std_Counter]

Produce next integer in a sequence 1,2,3,\.\.\.

### Inports:

-

### Outports:

integer
: Integer


****

## Actor: std.CountTimer(steps=9223372036854775807, sleep=0.1) [actor_std_CountTimer]

Produce a counter token on the output every period seconds
and for steps times, using a timer\.

### Inports:

-

### Outports:

integer
: Integer counter


****

## Actor: std.Delay(delay=0.1) [actor_std_Delay]

Pass input after a given delay

### Inports:

token
: anything


### Outports:

token
: anything


****

## Actor: std.Deselect() [actor_std_Deselect]

Route token from 'case\_true' or 'case\_false' to 'data' port depending on 'select'
Deselect assumes 'false' or 'true' as input, values outside that
range will default to 'case\_false'\.

### Inports:

case_false
: Token to output 'data' if select token is 'false'

case_true
: Token to output 'data' if select token is 'true'

select
: Select which inport will propagate to 'data' port


### Outports:

data
: Token from 'case_true' or 'case_false' port


****

## Component: std.Foo() [actor_std_Foo]

Someone\(TM\) should write some documentation for this component\.

### Inports:

in
: 


### Outports:

out
: 

### Requires: 

****

## Actor: std.Identity(dump=False) [actor_std_Identity]

forward a token unchanged

### Inports:

token
: a token


### Outports:

token
: the same token


****

## Actor: std.Init(data) [actor_std_Init]

Insert an initial token \(data\) before passing all others through

### Inports:

in
: Any token


### Outports:

out
: Data given as parameter followed by data from in port


****

## Actor: std.Join() [actor_std_Join]

Join two streams of tokens

### Inports:

token_1
: first token stream

token_2
: second token stream


### Outports:

token
: resulting token stream


****

## Component: std.Rap() [actor_std_Rap]

Rap\(\)
  Documentation please

### Inports:

inport
: 


### Outports:

outport
: 

### Requires: 

****

## Actor: std.RecTimer(delay=0.1) [actor_std_RecTimer]

Pass input after a given delay

### Inports:

token
: anything


### Outports:

token
: anything


****

## Component: std.Rip() [actor_std_Rip]

Rip\(\)
  Documentation please

### Inports:

inport
: 


### Outports:

outport
: 

### Requires: 

****

## Component: std.Rup() [actor_std_Rup]

Rup\(\)
  Documentation please

### Inports:

inport
: 


### Outports:

outport
: 

### Requires: 

****

## Actor: std.SampleHold(default=None) [actor_std_SampleHold]

Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value\.
Produce the held token on the 'out' port regardless of wether 'sample' is true or false\.
Assumes 'false' or 'true' as input to 'sample', other values are considered 'false'\.

### Inports:

sample
: Sample 'in' if true.

in
: A token


### Outports:

out
: The currently held token, or the 'default' argument if not sampled yet.


****

## Actor: std.Select() [actor_std_Select]

Route 'data' token to 'case\_true' or 'case\_false' port depending on 'select'
Select assumes false or true as input, values outside that
range will default to 'case\_false'\.

### Inports:

select
: Select output for token on 'data' port

data
: Token to send to 'case_true' or 'case_false' port


### Outports:

case_false
: Token from input 'data' if select token is false

case_true
: Token from input 'data' if select token is true


****

## Actor: std.Sequencer() [actor_std_Sequencer]

Interleave incoming tokens with EOS on outport\.

### Inports:

data_in
: Tokens, any kind.


### Outports:

data_out
: Tokens seen on input, interleaved with EOS


****

## Actor: std.Stringify(encoding=None) [actor_std_Stringify]

Consume a token and stringify its value

### Inports:

in
: 


### Outports:

out
: 


****

## Actor: std.Sum() [actor_std_Sum]

Read a number and compute a cumulative sum

### Inports:

integer
: Number


### Outports:

integer
: Cumulative sum


****

## Actor: std.Switch() [actor_std_Switch]

Switch data paths depending on 'switch'
Switch assumes 'false' or 'true' as input to 'switch', other values are considered 'false'\.

### Inports:

switch
: Switch data paths a->b, b->a if 'true, else a->a, b->b

a
: token

b
: token


### Outports:

a
: token

b
: token


****

## Actor: std.Terminator() [actor_std_Terminator]

Acts like a true sink\.
This behaviour is useful if an actor produces outputs that will never be used
in a particular application\. Because of how the runtime works, all output
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.

### Inports:

void
: A port that will consume tokens


### Outports:

-

****

## Actor: std.Trigger(tick, data) [actor_std_Trigger]

Pass on given \_data\_ every \_tick\_ seconds

### Inports:

-

### Outports:

data
: given data


****

## Actor: std.Void() [actor_std_Void]

Acts like a source but will never generate tokens\.
This behaviour is useful if an actor has inputs that will never be used
in a particular application\. Because of how the runtime works, all input
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.

### Inports:

-

### Outports:

void
: A port that will never produce tokens


****

## Actor: text.Format(fmt) [actor_text_Format]

Format output according to 'fmt' using dict
Format string uses "\{access\.key\.path\}" to access dict

### Inports:

dict
: 


### Outports:

text
: Formatted string


****

## Actor: text.LineJoin(delim="\n") [actor_text_LineJoin]

Join strings into a text token using delimiter 'delim' \(defaults to '\\n'\)
Consume consecutive strings until an end\-of\-stream \(EOSToken\) is received,
which triggers an output of the joined lines\. After receiving the EOFToken,
the LineJoin is reset and ready for new lines to join\.

### Inports:

line
: arbitrary string


### Outports:

text
: strings joined by


****

## Actor: text.PrefixString(prefix="-") [actor_text_PrefixString]

Prepends \<prefix\> to input tokens and passes them to ouput port as strings

### Inports:

in
: Text token


### Outports:

out
: Prefixed text token


****

## Actor: text.RegexMatch(regex) [actor_text_RegexMatch]

Apply the regex supplied as argument to the incoming text\.
If the regex matches, the text is routed to the 'match' output,
otherwise it is routed to the 'no\_match' output\.
If a \(single\) capture group is present, the captured result will
be routed to 'match' instead of the full match, but it the match
fails, the full input text will be routed to 'no\_match' just as
if no capture group was present\. Any additional capture groups
will be ignored\.

### Inports:

text
: text to match


### Outports:

match
: matching text or capture if capture group present

no_match
: input text if match fails


****

## Actor: text.WordCount() [actor_text_WordCount]

Count occurances of words in a stream of words\.

### Inports:

in
: a word


### Outports:

out
: count for each word


****

## Actor: time.Datetime() [actor_time_Datetime]

Return a dictionary with current date and time\.
The dictionary contains entries for:
century, year, month, day, hour, minute, second, timezone

### Inports:

trigger
: any token


### Outports:

datetime
: dictionary


****

## Actor: time.Timestamp() [actor_time_Timestamp]

Return the \(UTC\) time in seconds since Jan 1st 1970
Detailed information

### Inports:

trigger
: any token


### Outports:

timestamp
: floating point number


****

## Actor: web.OpenWeatherMap() [actor_web_OpenWeatherMap]

Fetch weather data for given city\.

### Inports:

city
: city to get


### Outports:

status
: 200/404/whatever

forecast
: json with requested data


****

## Actor: web.Twitter() [actor_web_Twitter]

Post incoming tokens \(text\) as twitter status

### Inports:

status
: A string


### Outports:

-

****

