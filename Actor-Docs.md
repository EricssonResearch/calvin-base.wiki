
## Calvin

Online documentation for actors included in the latest release.

### Modules:

[exception](#module_exception)  
This module provides actors related to exception handling.

[io](#module_io)  
This module organizes actors related to input and output.

[json](#module_json)  
This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

[media](#module_media)  
This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

[misc](#module_misc)  
This module organizes actors that cannot easily be categorized.

[net](#module_net)  
This module provides actor related to network access.

[std](#module_std)  
This module organizes actors related to standard operations and is expected to be available anywhere.

[text](#module_text)  
This module organizes actors related to text processing.

[web](#module_web)  
This module organizes actors related to text processing.

### Actors:

-   

------------------------------------------------------------------------

## Module: exception <a name="module_exception"></a>

This module provides actors related to exception handling.

A common case of exception is end-of-stream (EOS) that indicates that the source cannot produce anymore tokens, e.g. when a file reader reaches the end of the file. Depending the application, this may or may not indicated that the process has completed execution, on possible scenario is that a file reader will start reading another file after reaching the end of a first file. It is up to the application developer to decide how to interpret EOS tokens.

Another common use of EOS tokens is to create lists and dictionaries with varying number of members, see docs for module 'json', in particular 'json.List' and 'json.Dict'.

### Modules:

-   

### Actors:

[ExceptionHandler](#actor_exception_ExceptionHandler)  
Scan tokens for Exceptions.

[IsEOS](#actor_exception_IsEOS)  
Return 'true' if token is EOS-token

------------------------------------------------------------------------

## Module: io <a name="module_io"></a>

This module organizes actors related to input and output.

### Modules:

-   

### Actors:

[FileReader](#actor_io_FileReader)  
Read a file line by line, and send each line as a token on output port

[FileWriter](#actor_io_FileWriter)  
Writes input 'data' to file 'basename' + some counter + '.' + suffix

[GPIOPWM](#actor_io_GPIOPWM)  
GPIO pulse width modulation on <pin>.

[GPIOReader](#actor_io_GPIOReader)  
Edge triggered GPIO state reader for pin <pin>

[GPIOWriter](#actor_io_GPIOWriter)  
Set state of GPIO pin <pin>.

[Log](#actor_io_Log)  
Write data to calvin log using specified loglevel.

[Print](#actor_io_Print)  
Print tokens to suitable device

[SerialPort](#actor_io_SerialPort)  
Read/write data from serial port.

[StandardIn](#actor_io_StandardIn)  
Reads from Standard IN, and send each read line as a token on output port

[StandardOut](#actor_io_StandardOut)  
Write tokens to standard output

------------------------------------------------------------------------

## Module: json <a name="module_json"></a>

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

### Modules:

-   

### Actors:

[Dict](#actor_json_Dict)  
Create a dict

[FromString](#actor_json_FromString)  
Transform JSON-formatted string to value

[GetValue](#actor_json_GetValue)  
Extract a value from a container using key/index

[Items](#actor_json_Items)  
Produce all items from a list as a sequence of tokens.

[List](#actor_json_List)  
Create a list.

[SetValue](#actor_json_SetValue)  
Modify a container (list or dictionary)

[ToString](#actor_json_ToString)  
Transform data to JSON-string

------------------------------------------------------------------------

## Module: media <a name="module_media"></a>

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings.

### Modules:

-   

### Actors:

[Camera](#actor_media_Camera)  
When input trigger goes high fetch image from given device.

[FaceDetect](#actor_media_FaceDetect)  
Detect faces in a jpg-image

[ImageRenderer](#actor_media_ImageRenderer)  
Render image.

[IPCamera](#actor_media_IPCamera)  
When input trigger goes high, fetch image from given device.

[MediaPlayer](#actor_media_MediaPlayer)  
Play media file <mediafile>.

------------------------------------------------------------------------

## Module: misc <a name="module_misc"></a>

This module organizes actors that cannot easily be categorized.

### Modules:

-   

### Actors:

[ExplicitStateExample](#actor_misc_ExplicitStateExample)  
Demonstrate (and test) explicit state handling in actors.

[OPCServer](#actor_misc_OPCServer)  
An OPC Server.

------------------------------------------------------------------------

## Module: net <a name="module_net"></a>

This module provides actor related to network access.

### Modules:

-   

### Actors:

[BasicAuthHeader](#actor_net_BasicAuthHeader)  
Generate Basic Authorization header from username/password

[HTTPGet](#actor_net_HTTPGet)  
Get contents of URL

[HTTPPost](#actor_net_HTTPPost)  
POST data to URL, retrieving reply

[HTTPPut](#actor_net_HTTPPut)  
PUT data to URL, retrieving reply

[TCPClient](#actor_net_TCPClient)  
Etablish a TCP connection and forward all tokens.

[TCPServer](#actor_net_TCPServer)  
Etablish a TCP connection and forward all tokens except EOST on this connection.

[UDPListener](#actor_net_UDPListener)  
Listen for UDP messages on a given port.

[UDPSender](#actor_net_UDPSender)  
Send all incoming tokens to given address/port over UDP

------------------------------------------------------------------------

## Module: std <a name="module_std"></a>

This module organizes actors related to standard operations and is expected to be available anywhere.

### Modules:

-   

### Actors:

[Alternate](#actor_std_Alternate)  
Alternating between two streams of tokens

[Alternate3](#actor_std_Alternate3)  
Alternating between three streams of tokens

[ClassicDelay](#actor_std_ClassicDelay)  
After first token, pass on token once every 'delay' seconds.

[Compare](#actor_std_Compare)  
Perform a OP b where OP is the comparison operator passed as (a string) argument.

[Constant](#actor_std_Constant)  
Send predetermined data on output.

[Constantify](#actor_std_Constantify)  
Consume a token and produce a constant

[Counter](#actor_std_Counter)  
Produce next integer in a sequence 1,2,3,...

[CountTimer](#actor_std_CountTimer)  
Produce a counter token on the output every period seconds

[Delay](#actor_std_Delay)  
Pass input after a given delay

[Deselect](#actor_std_Deselect)  
Route token from 'case\_true' or 'case\_false' to 'data' port depending on 'select'

[Identity](#actor_std_Identity)  
forward a token unchanged

[Init](#actor_std_Init)  
Insert an initial token (data) before passing all others through

[Join](#actor_std_Join)  
Join two streams of tokens

[RecTimer](#actor_std_RecTimer)  
Pass input after a given delay

[SampleHold](#actor_std_SampleHold)  
Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value.

[Select](#actor_std_Select)  
Route 'data' token to 'case\_true' or 'case\_false' port depending on 'select'

[Sequencer](#actor_std_Sequencer)  
Interleave incoming tokens with EOS on outport.

[Stringify](#actor_std_Stringify)  
Consume a token and stringify its value

[Sum](#actor_std_Sum)  
Read a number and compute a cumulative sum

[Switch](#actor_std_Switch)  
Switch data paths depending on 'switch'

[Terminator](#actor_std_Terminator)  
Acts like a true sink.

[Trigger](#actor_std_Trigger)  
Pass on given *data* every *tick* seconds

[Void](#actor_std_Void)  
Acts like a source but will never generate tokens.

------------------------------------------------------------------------

## Module: text <a name="module_text"></a>

This module organizes actors related to text processing.

### Modules:

-   

### Actors:

[Format](#actor_text_Format)  
Format output according to 'fmt' using dict

[LineJoin](#actor_text_LineJoin)  
Join strings into a text token using delimiter 'delim' (defaults to '')

[PrefixString](#actor_text_PrefixString)  
Prepends <prefix> to input tokens and passes them to ouput port as strings

[RegexMatch](#actor_text_RegexMatch)  
Apply the regex supplied as argument to the incoming text.

[WordCount](#actor_text_WordCount)  
Count occurances of words in a stream of words.

------------------------------------------------------------------------

## Module: web <a name="module_web"></a>

This module organizes actors related to text processing.

### Modules:

-   

### Actors:

[OpenWeatherMap](#actor_web_OpenWeatherMap)  
Fetch weather data for given city.

[Twitter](#actor_web_Twitter)  
Post incoming tokens (text) as twitter status

------------------------------------------------------------------------

## Actor: exception.ExceptionHandler(replacement=None, replace=False) <a name="actor_exception_ExceptionHandler"></a>

Scan tokens for Exceptions. Any non-exception or EOS is simply passed on. Exceptions other than EOS are replaced with an EOS token on the ouput 'token' port unless optional 'replace' argument is true, in which case 'replacement' argument (defaults to null) is produced. Any exception (including EOS) are produces its reason on the 'status' output port.

### Inports:

token  
any token

### Outports:

token  
input token or EOS/replacement on exception

status  
reason for any exception tokens encountered (including EOS)

------------------------------------------------------------------------

## Actor: exception.IsEOS() <a name="actor_exception_IsEOS"></a>

Return 'true' if token is EOS-token

### Inports:

token  
any token

### Outports:

status  
'true' if input token is EOS-token, false otherwise

------------------------------------------------------------------------

## Actor: io.FileReader() <a name="actor_io_FileReader"></a>

Read a file line by line, and send each line as a token on output port

### Inports:

filename  
File to read. If file doesn't exist, an ExceptionToken is produced

### Outports:

out  
Each token is a line of text, or EOSToken.

------------------------------------------------------------------------

## Actor: io.FileWriter(basename, suffix="") <a name="actor_io_FileWriter"></a>

Writes input 'data' to file 'basename' + some counter + '.' + suffix End of stream token changes file

### Inports:

data  
data

### Outports:

-   

------------------------------------------------------------------------

## Actor: io.GPIOPWM(gpio\_pin, frequency, dutycycle) <a name="actor_io_GPIOPWM"></a>

GPIO pulse width modulation on &lt;pin&gt;.

### Inports:

dutycycle  
change dutycycle

frequency  
change frequency

### Outports:

-   

------------------------------------------------------------------------

## Actor: io.GPIOReader(gpio\_pin, edge, pull) <a name="actor_io_GPIOReader"></a>

Edge triggered GPIO state reader for pin &lt;pin&gt;

### Inports:

-   

### Outports:

state  
0/1 when low/high edge detected

------------------------------------------------------------------------

## Actor: io.GPIOWriter(gpio\_pin) <a name="actor_io_GPIOWriter"></a>

Set state of GPIO pin &lt;pin&gt;.

### Inports:

state  
1/0 for state high/low

### Outports:

-   

------------------------------------------------------------------------

## Actor: io.Log(loglevel) <a name="actor_io_Log"></a>

Write data to calvin log using specified loglevel. Supported loglevels: INFO, WARNING, ERROR

### Inports:

data  
data to be logger

### Outports:

-   

------------------------------------------------------------------------

## Actor: io.Print() <a name="actor_io_Print"></a>

Print tokens to suitable device

### Inports:

token  
Any token

### Outports:

-   

------------------------------------------------------------------------

## Actor: io.SerialPort(devicename, baudrate, parity="N", bytesize=8, xonxoff=0, rtscts=0, timeout=0, stopbits=1) <a name="actor_io_SerialPort"></a>

Read/write data from serial port.

### Inports:

in  
Tokens to write.

### Outports:

out  
Tokens read.

------------------------------------------------------------------------

## Actor: io.StandardIn() <a name="actor_io_StandardIn"></a>

Reads from Standard IN, and send each read line as a token on output port

### Inports:

-   

### Outports:

out  
Each token is a line of text, or EOSToken.

------------------------------------------------------------------------

## Actor: io.StandardOut(store\_tokens=False, quiet=False) <a name="actor_io_StandardOut"></a>

Write tokens to standard output

### Inports:

token  
Any token

### Outports:

-   

------------------------------------------------------------------------

## Actor: json.Dict(n=1) <a name="actor_json_Dict"></a>

Create a dict Consume 'n' key/value pairs to produce a dictionary, 'n' defaults to 1. If 'n' is zero or negative, consume key/value pairs until EOS encountered on both input ports. If EOS is only encountered on one port, produce an execption.

### Inports:

key  
key must be string

value  
can be any token

### Outports:

dict  
dictionary or Exception

------------------------------------------------------------------------

## Actor: json.FromString(exception\_output=None) <a name="actor_json_FromString"></a>

Transform JSON-formatted string to value Invalid input will produce an Exception token as output unless another value is supplied through the optional 'exception\_output' argument. N.B. Using 'null' for 'exception\_output' will produce an ExceptionToken rather than 'null'.

### Inports:

string  
JSON-formatted string

### Outports:

data  
data read from input string

------------------------------------------------------------------------

## Actor: json.GetValue() <a name="actor_json_GetValue"></a>

Extract a value from a container using key/index If container is a list then the key must be an integer index (zero-based), or a list of indices if for nested lists. If container is a dictionary the key must be a string or list of (string) keys for nested dictionaries. It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists. Produce an ExceptionToken if mapping between key and (sub-)container is incorrect, or if a integer index is out of range, or key is not present in dictionary.

### Inports:

container  
a dictionary, list or a nested mix of them

key  
index (integer), key (string), or a (possibly mixed) list for nested containers

### Outports:

value  
value for the key/index/list

------------------------------------------------------------------------

## Actor: json.Items() <a name="actor_json_Items"></a>

Produce all items from a list as a sequence of tokens. Produce an exception token if data is not a list.

### Inports:

list  
a list

### Outports:

item  
items of list in order

------------------------------------------------------------------------

## Actor: json.List(pre\_list=None, post\_list=None, n=1) <a name="actor_json_List"></a>

Create a list. Consumes 'n' tokens to produce a list, 'n' defaults to 1. If 'n' is zero or negative, consumes tokens until EOS encountered (variable list length). The optional arguments pre\_list and post\_list are used to prepend and extend the list before delivering the final list. Will produce an ExceptionToken if EOS is encountered when n &gt; 0, or if an ExceptionToken is encountered regardless of value of 'n'.

### Inports:

item  
items to append to list

### Outports:

list  
a list of consumed items

------------------------------------------------------------------------

## Actor: json.SetValue() <a name="actor_json_SetValue"></a>

Modify a container (list or dictionary) If container is a list then the key must be an integer index (zero-based), or a list of indices if for nested lists. If container is a dictionary the key must be a string or list of (string) keys for nested dictionaries. It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists. Produce an ExceptionToken if mapping between key and (sub-)container is incorrect, or if a integer index is out of range. N.B. This actor will incur a performance penalty from a deep copy operation. Use wisely.

### Inports:

container  
a list or dictionary

key  
index (integer), key (string), or a (possibly mixed) list for nested containers

value  
value to set

### Outports:

container  
a modified container

------------------------------------------------------------------------

## Actor: json.ToString(exception\_output=None) <a name="actor_json_ToString"></a>

Transform data to JSON-string Exception tokens will produce "null" as output unless another value is supplied through the optional 'exception\_output' argument.

### Inports:

data  
any kind of token

### Outports:

string  
JSON-formatted string

------------------------------------------------------------------------

## Actor: media.Camera(device=0, width=640, height=480) <a name="actor_media_Camera"></a>

When input trigger goes high fetch image from given device.

### Inports:

trigger  
binary input

### Outports:

image  
generated image

------------------------------------------------------------------------

## Actor: media.FaceDetect() <a name="actor_media_FaceDetect"></a>

Detect faces in a jpg-image

### Inports:

image  
Image to analyze

### Outports:

faces  
non-zero if face detected

------------------------------------------------------------------------

## Actor: media.ImageRenderer(width=640, height=480) <a name="actor_media_ImageRenderer"></a>

Render image.

### Inports:

image  
image to render

### Outports:

-   

------------------------------------------------------------------------

## Actor: media.IPCamera() <a name="actor_media_IPCamera"></a>

When input trigger goes high, fetch image from given device.

### Inports:

trigger  
binary input

### Outports:

image  
generated image

status  
200/404/whatever

------------------------------------------------------------------------

## Actor: media.MediaPlayer(media\_file) <a name="actor_media_MediaPlayer"></a>

Play media file &lt;mediafile&gt;.

### Inports:

play  
Play <mediafile> when True

### Outports:

-   

------------------------------------------------------------------------

## Actor: misc.ExplicitStateExample() <a name="actor_misc_ExplicitStateExample"></a>

Demonstrate (and test) explicit state handling in actors. In order to migrate this actor, potentially to non-python platforms, we need to explicitly handle set/get state for the custom wrap object.

### Inports:

token  
any token

### Outports:

token  
a string with input token wrapped in '(((' and ')))'

------------------------------------------------------------------------

## Actor: misc.OPCServer() <a name="actor_misc_OPCServer"></a>

An OPC Server.

### Inports:

operation  
struct with variable name, and new value, or omit for read

### Outports:

result  
struct containing current value,

------------------------------------------------------------------------

## Actor: net.BasicAuthHeader() <a name="actor_net_BasicAuthHeader"></a>

Generate Basic Authorization header from username/password

### Inports:

credential  
JSon with values for "username" and "password"

### Outports:

header  
Authorization header

------------------------------------------------------------------------

## Actor: net.HTTPGet() <a name="actor_net_HTTPGet"></a>

Get contents of URL

### Inports:

URL  
URL to get

params  
Optional parameters to request as a JSON dictionary

header  
JSON dictionary with headers to include in request

### Outports:

status  
200/404/whatever

header  
JSON dictionary of incoming headers

data  
body of request

------------------------------------------------------------------------

## Actor: net.HTTPPost() <a name="actor_net_HTTPPost"></a>

POST data to URL, retrieving reply

### Inports:

URL  
URL to post to

params  
Optional parameters to request as a JSON dictionary

header  
JSON dictionary with headers to include in request

data  
data to send to URL

### Outports:

status  
200/404/whatever

header  
JSON dictionary of incoming headers

data  
body of request

------------------------------------------------------------------------

## Actor: net.HTTPPut() <a name="actor_net_HTTPPut"></a>

PUT data to URL, retrieving reply

### Inports:

URL  
URL to get

params  
Optional parameters to request as a JSON dictionary

header  
JSON dictionary with headers to include in request

data  
data to send to URL

### Outports:

status  
200/404/whatever

header  
JSON dictionary of incoming headers

data  
body of request

------------------------------------------------------------------------

## Actor: net.TCPClient(delimiter="", mode="delimiter") <a name="actor_net_TCPClient"></a>

Etablish a TCP connection and forward all tokens. Any recevied data on the TCP connection is forwarded according to protocol.

### Inports:

data\_in  
Each received token will be sent out through the TCP connection.

control\_in  
Each received token will be sent out through the TCP connection.

### Outports:

data\_out  
Data received on the TCP connection will be sent as tokens.

------------------------------------------------------------------------

## Actor: net.TCPServer(delimiter="", max\_length=8192, mode="line") <a name="actor_net_TCPServer"></a>

Etablish a TCP connection and forward all tokens except EOST on this connection. Any recevied data on the TCP connection is forwarded according to either Line mode or Raw mode.

### Inports:

host  
The host name as a string

port  
The port number

handle  
A handle to the connection for which the data is meant.

token  
Each received token will be sent to the client matching the handle.

### Outports:

handle  
A handle to the connection from which the data was received.

token  
Data received on the TCP connection will be sent as tokens.

------------------------------------------------------------------------

## Actor: net.UDPListener() <a name="actor_net_UDPListener"></a>

Listen for UDP messages on a given port. Control port takes control commands of the form (uri only applicable for connect.) { "command" : "connect"/"disconnect", "uri": "udp://&lt;ipv4 address&gt;:&lt;port&gt;" }

### Inports:

control\_in  
JSON containing host & port to listen to.

### Outports:

data\_out  
Data received on the UDP port will be sent as tokens.

------------------------------------------------------------------------

## Actor: net.UDPSender() <a name="actor_net_UDPSender"></a>

Send all incoming tokens to given address/port over UDP Control port takes control commands of the form (uri only applicable for connect.) { "command" : "connect"/"disconnect", "uri": "udp://&lt;address&gt;:&lt;port&gt;" }

### Inports:

data\_in  
Each received token will be sent to address set via control port

control\_in  
Control port

### Outports:

-   

------------------------------------------------------------------------

## Actor: std.Alternate() <a name="actor_std_Alternate"></a>

Alternating between two streams of tokens

### Inports:

token\_1  
first token stream

token\_2  
second token stream

### Outports:

token  
resulting token stream

------------------------------------------------------------------------

## Actor: std.Alternate3() <a name="actor_std_Alternate3"></a>

Alternating between three streams of tokens

### Inports:

token\_1  
first token stream

token\_2  
second token stream

token\_3  
third token stream

### Outports:

token  
resulting token stream

------------------------------------------------------------------------

## Actor: std.ClassicDelay(delay=0.1) <a name="actor_std_ClassicDelay"></a>

After first token, pass on token once every 'delay' seconds.

### Inports:

token  
anything

### Outports:

token  
anything

------------------------------------------------------------------------

## Actor: std.Compare(op) <a name="actor_std_Compare"></a>

Perform a OP b where OP is the comparison operator passed as (a string) argument. Allowed values for OP are: =, &lt;, &gt;, &lt;=, &gt;=, !=

### Inports:

a  
a token

b  
a token

### Outports:

result  
true or false according to result of 'a' OP 'b'

------------------------------------------------------------------------

## Actor: std.Constant(data, dump=False, n=1) <a name="actor_std_Constant"></a>

Send predetermined data on output.

### Inports:

-   

### Outports:

token  
Some data

------------------------------------------------------------------------

## Actor: std.Constantify(constant) <a name="actor_std_Constantify"></a>

Consume a token and produce a constant

### Inports:

in  

### Outports:

out  

------------------------------------------------------------------------

## Actor: std.Counter() <a name="actor_std_Counter"></a>

Produce next integer in a sequence 1,2,3,...

### Inports:

-   

### Outports:

integer  
Integer

------------------------------------------------------------------------

## Actor: std.CountTimer(steps=9223372036854775807, sleep=0.1) <a name="actor_std_CountTimer"></a>

Produce a counter token on the output every period seconds and for steps times, using a timer.

### Inports:

-   

### Outports:

integer  
Integer counter

------------------------------------------------------------------------

## Actor: std.Delay(delay=0.1) <a name="actor_std_Delay"></a>

Pass input after a given delay

### Inports:

token  
anything

### Outports:

token  
anything

------------------------------------------------------------------------

## Actor: std.Deselect() <a name="actor_std_Deselect"></a>

Route token from 'case\_true' or 'case\_false' to 'data' port depending on 'select' Deselect assumes 'false' or 'true' as input, values outside that range will default to 'case\_false'.

### Inports:

case\_false  
Token to output 'data' if select token is 'false'

case\_true  
Token to output 'data' if select token is 'true'

select  
Select which inport will propagate to 'data' port

### Outports:

data  
Token from 'case\_true' or 'case\_false' port

------------------------------------------------------------------------

## Actor: std.Identity(dump=False) <a name="actor_std_Identity"></a>

forward a token unchanged

### Inports:

token  
a token

### Outports:

token  
the same token

------------------------------------------------------------------------

## Actor: std.Init(data) <a name="actor_std_Init"></a>

Insert an initial token (data) before passing all others through

### Inports:

in  
Any token

### Outports:

out  
Data given as parameter followed by data from in port

------------------------------------------------------------------------

## Actor: std.Join() <a name="actor_std_Join"></a>

Join two streams of tokens

### Inports:

token\_1  
first token stream

token\_2  
second token stream

### Outports:

token  
resulting token stream

------------------------------------------------------------------------

## Actor: std.RecTimer(delay=0.1) <a name="actor_std_RecTimer"></a>

Pass input after a given delay

### Inports:

token  
anything

### Outports:

token  
anything

------------------------------------------------------------------------

## Actor: std.SampleHold(default=None) <a name="actor_std_SampleHold"></a>

Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value. Produce the held token on the 'out' port regardless of wether 'sample' is true or false. Assumes 'false' or 'true' as input to 'sample', other values are considered 'false'.

### Inports:

sample  
Sample 'in' if true.

in  
A token

### Outports:

out  
The currently held token, or the 'default' argument if not sampled yet.

------------------------------------------------------------------------

## Actor: std.Select() <a name="actor_std_Select"></a>

Route 'data' token to 'case\_true' or 'case\_false' port depending on 'select' Select assumes false or true as input, values outside that range will default to 'case\_false'.

### Inports:

select  
Select output for token on 'data' port

data  
Token to send to 'case\_true' or 'case\_false' port

### Outports:

case\_false  
Token from input 'data' if select token is false

case\_true  
Token from input 'data' if select token is true

------------------------------------------------------------------------

## Actor: std.Sequencer() <a name="actor_std_Sequencer"></a>

Interleave incoming tokens with EOS on outport.

### Inports:

data\_in  
Tokens, any kind.

### Outports:

data\_out  
Tokens seen on input, interleaved with EOS

------------------------------------------------------------------------

## Actor: std.Stringify() <a name="actor_std_Stringify"></a>

Consume a token and stringify its value

### Inports:

in  

### Outports:

out  

------------------------------------------------------------------------

## Actor: std.Sum() <a name="actor_std_Sum"></a>

Read a number and compute a cumulative sum

### Inports:

integer  
Number

### Outports:

integer  
Cumulative sum

------------------------------------------------------------------------

## Actor: std.Switch() <a name="actor_std_Switch"></a>

Switch data paths depending on 'switch' Switch assumes 'false' or 'true' as input to 'switch', other values are considered 'false'.

### Inports:

switch  
Switch data paths a-&gt;b, b-&gt;a if 'true, else a-&gt;a, b-&gt;b

a  
token

b  
token

### Outports:

a  
token

b  
token

------------------------------------------------------------------------

## Actor: std.Terminator() <a name="actor_std_Terminator"></a>

Acts like a true sink. This behaviour is useful if an actor produces outputs that will never be used in a particular application. Because of how the runtime works, all output ports must be connected before the application can run, so leaving a port unconnected is not an option.

### Inports:

void  
A port that will consume tokens

### Outports:

-   

------------------------------------------------------------------------

## Actor: std.Trigger(tick, data) <a name="actor_std_Trigger"></a>

Pass on given \_data\_ every \_tick\_ seconds

### Inports:

-   

### Outports:

data  
given data

------------------------------------------------------------------------

## Actor: std.Void() <a name="actor_std_Void"></a>

Acts like a source but will never generate tokens. This behaviour is useful if an actor has inputs that will never be used in a particular application. Because of how the runtime works, all input ports must be connected before the application can run, so leaving a port unconnected is not an option.

### Inports:

-   

### Outports:

void  
A port that will never produce tokens

------------------------------------------------------------------------

## Actor: text.Format(fmt) <a name="actor_text_Format"></a>

Format output according to 'fmt' using dict Format string uses "{access.key.path}" to access dict

### Inports:

dict  

### Outports:

text  
Formatted string

------------------------------------------------------------------------

## Actor: text.LineJoin(delim="") <a name="actor_text_LineJoin"></a>

Join strings into a text token using delimiter 'delim' (defaults to '\\n') Consume consecutive strings until an end-of-stream (EOSToken) is received, which triggers an output of the joined lines. After receiving the EOFToken, the LineJoin is reset and ready for new lines to join.

### Inports:

line  
arbitrary string

### Outports:

text  
strings joined by

------------------------------------------------------------------------

## Actor: text.PrefixString(prefix="-") <a name="actor_text_PrefixString"></a>

Prepends &lt;prefix&gt; to input tokens and passes them to ouput port as strings

### Inports:

in  
Text token

### Outports:

out  
Prefixed text token

------------------------------------------------------------------------

## Actor: text.RegexMatch(regex) <a name="actor_text_RegexMatch"></a>

Apply the regex supplied as argument to the incoming text. If the regex matches, the text is routed to the 'match' output, otherwise it is routed to the 'no\_match' output. If a (single) capture group is present, the captured result will be routed to 'match' instead of the full match, but it the match fails, the full input text will be routed to 'no\_match' just as if no capture group was present. Any additional capture groups will be ignored.

### Inports:

text  
text to match

### Outports:

match  
matching text or capture if capture group present

no\_match  
input text if match fails

------------------------------------------------------------------------

## Actor: text.WordCount() <a name="actor_text_WordCount"></a>

Count occurances of words in a stream of words.

### Inports:

in  
a word

### Outports:

out  
count for each word

------------------------------------------------------------------------

## Actor: web.OpenWeatherMap() <a name="actor_web_OpenWeatherMap"></a>

Fetch weather data for given city.

### Inports:

city  
city to get

### Outports:

status  
200/404/whatever

forecast  
json with requested data

------------------------------------------------------------------------

## Actor: web.Twitter() <a name="actor_web_Twitter"></a>

Post incoming tokens (text) as twitter status

### Inports:

status  
A string

### Outports:

-   

------------------------------------------------------------------------

