## Module: Calvin <a name="Calvin"></a>

A systematic approach to handling impedence mismatch in IoT\.

### Modules:

[chart](#chart)  

Actors related to charts

[exception](#exception)  

This module provides actors related to exception handling\.

[io](#io)  

This module organizes actors related to input and output\.

[json](#json)  

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

[media](#media)  

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

[misc](#misc)  

This module organizes actors that cannot easily be categorized\.

[net](#net)  

This module provides actors related to network access\.

[sensor](#sensor)  

Actors related to sensors and other hardware

[std](#std)  

This module organizes actors related to standard operations and is expected to be available anywhere\.

[test](#test)  

This module organizes actors related to testing of Calvin and is only expected to be available during test\.

[text](#text)  

This module organizes actors related to text processing\.

[time](#time)  

Actors related to timing\.

[web](#web)  

Actors related to timing\.




[\[Top\]](#Calvin)

## Module: chart <a name="chart"></a>

Actors related to charts



### Actors:

[DynamicHBar](#chart_DynamicHBar)  

An actor for creating dynamic horizontal bar charts\.

[DynamicLine](#chart_DynamicLine)  

An actor for creating dynamic line charts\.

[DynamicVBar](#chart_DynamicVBar)  

An actor for creating dynamic vertical bar charts\.

[Meter](#chart_Meter)  

An actor for creating meter charts with the meter showing latest value

[StaticHBar](#chart_StaticHBar)  

An actor for creating horizontal bar charts\.

[StaticVBar](#chart_StaticVBar)  

An actor for creating vertical bar charts\.


[\[Top\]](#Calvin)

## Module: exception <a name="exception"></a>

This module provides actors related to exception handling\.

A common case of exception is end\-of\-stream \(EOS\) that indicates that the source cannot produce anymore tokens, e\.g\. when a file reader reaches the end of the file\.
Depending the application, this may or may not indicated that the process has completed execution, on possible scenario is that a file reader will start reading another file after reaching the end of a first file\. It is up to the application developer to decide how to interpret EOS tokens\.

Another common use of EOS tokens is to create lists and dictionaries with varying number of members, see docs for module &#x27;json&#x27;, in particular &#x27;json\.List&#x27; and &#x27;json\.Dict&#x27;\.



### Actors:

[ExceptionHandler](#exception_ExceptionHandler)  

Scan tokens for Exceptions\.

[IsEOS](#exception_IsEOS)  

Return &#x27;true&#x27; if token is EOS\-token


[\[Top\]](#Calvin)

## Module: io <a name="io"></a>

This module organizes actors related to input and output\.



### Actors:

[Display](#io_Display)  

Control a display

[FileReader](#io_FileReader)  

Read a file line by line, and send each line as a token on output port

[FileWriter](#io_FileWriter)  

Writes input &#x27;data&#x27; to file &#x27;basename&#x27; \+ some counter \+ &#x27;\.&#x27; \+ suffix

[GPIOPWM](#io_GPIOPWM)  

GPIO pulse width modulation on \&lt;pin\&gt;\.

[GPIOReader](#io_GPIOReader)  

Edge triggered GPIO state reader for pin \&lt;pin\&gt;

[GPIOWriter](#io_GPIOWriter)  

Set state of GPIO pin \&lt;pin\&gt;\.

[Log](#io_Log)  

Write data to calvin log using specified loglevel\.

[Print](#io_Print)  

Print data to standard out of runtime\. Note that what constitutes standard out varies\.

[SerialPort](#io_SerialPort)  

Read/write data from serial port\.

[StandardIn](#io_StandardIn)  

Reads from Standard IN, and send each read line as a token on output port


[\[Top\]](#Calvin)

## Module: json <a name="json"></a>

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.



### Actors:

[CollectCompleteDict](#json_CollectCompleteDict)  

Collect tokens from token port, forming a dict according to mapping\. Will only produce

[CollectDict](#json_CollectDict)  

Collect tokens from token port, forming a dict according to mapping\. May produce

[Dict](#json_Dict)  

Create a dict

[DispatchDict](#json_DispatchDict)  

Route tokens to the ports connected to the fan\-out port token according to &#x27;mapping&#x27;

[FromString](#json_FromString)  

Transform JSON\-formatted string to value

[GetValue](#json_GetValue)  

Extract a value from a container using key/index

[GetValues](#json_GetValues)  

Extract values from a container using list of keys/indices

[Items](#json_Items)  

Produce all items from a list as a sequence of tokens\.

[List](#json_List)  

Create a list\.

[SetDefault](#json_SetDefault)  

Modify a dictionary part of container if key does not exist \(key must be string\)

[SetDefaults](#json_SetDefaults)  

Modify a dictionary part of container if key does not exist \(key must be string\)

[SetValue](#json_SetValue)  

Modify a container \(list or dictionary\)

[SetValues](#json_SetValues)  

Modify a container \(list or dictionary\)

[ToString](#json_ToString)  

Transform data to JSON\-string


[\[Top\]](#Calvin)

## Module: media <a name="media"></a>

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.



### Actors:

[Camera](#media_Camera)  

When input trigger goes high fetch image from given device\.

[FaceDetect](#media_FaceDetect)  

Detect faces in a jpg\-image

[ImageRenderer](#media_ImageRenderer)  

Render image\.

[IPCamera](#media_IPCamera)  

When input trigger goes high, fetch image from given device\.

[MediaPlayer](#media_MediaPlayer)  

Play media file  \&lt;mediafile\&gt;\.

[Speak](#media_Speak)  

Speak token out loud


[\[Top\]](#Calvin)

## Module: misc <a name="misc"></a>

This module organizes actors that cannot easily be categorized\.



### Actors:

[CalvinDeployerA](#misc_CalvinDeployerA)  

Deploys a calvin script to a runtime

[ExplicitStateExample](#misc_ExplicitStateExample)  

Demonstrate \(and test\) explicit state handling in actors\.


[\[Top\]](#Calvin)

## Module: net <a name="net"></a>

This module provides actors related to network access\.



### Actors:

[BasicAuthHeader](#net_BasicAuthHeader)  

Generate Basic Authorization header from username/password

[HTTPGet](#net_HTTPGet)  

Get contents of URL

[HTTPPost](#net_HTTPPost)  

POST data to URL, retrieving reply

[HTTPPut](#net_HTTPPut)  

PUT data to URL, retrieving reply

[LWM2MRead](#net_LWM2MRead)  

Read value of LWM2M device via a LWM2M server\.

[MQTTPublisher](#net_MQTTPublisher)  

Publish all incoming messages to given broker&quot;

[MQTTSubscriber](#net_MQTTSubscriber)  

Subscribe to given topics \(list of mqtt \), output messages on message\-port

[OPCUAPoller](#net_OPCUAPoller)  

An OPCUA Client\. Connects to given OPCUA server and polls given node id&#x27;s at given interval

[OPCUASubscriber](#net_OPCUASubscriber)  

An OPCUA Client\. Connects to given OPCUA server and sets up subscriptions for given node id&#x27;s

[SimpleUDP](#net_SimpleUDP)  

Send all incoming tokens to given address/port over UDP

[TCPClient](#net_TCPClient)  

Etablish a TCP connection and forward all tokens\.

[TCPServer](#net_TCPServer)  

Etablish a TCP connection and forward all tokens except EOST on this connection\.

[UDPListener](#net_UDPListener)  

Listen for UDP messages on a given port\.

[UDPSender](#net_UDPSender)  

Send all incoming tokens to given address/port over UDP


[\[Top\]](#Calvin)

## Module: sensor <a name="sensor"></a>

Actors related to sensors and other hardware



### Actors:

[Distance](#sensor_Distance)  

Measure distance\. Takes the frequency of measurements, in Hz, as input\.

[EnclosureCPUTemperature](#sensor_EnclosureCPUTemperature)  

Read CPU temperature of servers in an enclosure

[EnclosureFanSpeed](#sensor_EnclosureFanSpeed)  

Read fan speeds of enclosure

[EnclosurePowerUsage](#sensor_EnclosurePowerUsage)  

Read PowerUsage of enclosure

[EnclosureRoomTemperature](#sensor_EnclosureRoomTemperature)  

Read Room temperature of enclosure

[Humidity](#sensor_Humidity)  

Read Humidity when told to

[KubectlCpuUsage](#sensor_KubectlCpuUsage)  

Get cpu usage of Kubernetes cluster

[KubectlMemUsage](#sensor_KubectlMemUsage)  

Get mem usage of Kubernetes cluster

[RFIDReader](#sensor_RFIDReader)  

RFIDReader \- read MIFare Classic/ultralight when present, write incoming data to it\.

[RotaryEncoder](#sensor_RotaryEncoder)  

Read a knob to see which way it turned\.

[Temperature](#sensor_Temperature)  

Read temperature when told to


[\[Top\]](#Calvin)

## Module: std <a name="std"></a>

This module organizes actors related to standard operations and is expected to be available anywhere\.



### Actors:

[Alternate](#std_Alternate)  

Fetch tokens from the fan\-in port in the order given by the argument &#x27;order&#x27;

[Alternate2](#std_Alternate2)  

Alternating between two streams of tokens

[Alternate3](#std_Alternate3)  

Alternating between three streams of tokens

[Burn](#std_Burn)  

forward a token unchanged and Burns cycles

[ClassicDelay](#std_ClassicDelay)  

After first token, pass on token once every &#x27;delay&#x27; seconds\.

[Collect](#std_Collect)  

Collect tokens from many ports on the inport

[Compare](#std_Compare)  

Perform a OP b where OP is the comparison operator passed as \(a string\) argument\.

[Compute](#std_Compute)  

Perform a OP b where OP is the operator passed as \(a string\) argument\.

[Constant](#std_Constant)  

Send predetermined data on output\.

[Constantify](#std_Constantify)  

Consume a token and produce a constant

[Counter](#std_Counter)  

Produce next integer in a sequence 1,2,3,\.\.\.

[CountTimer](#std_CountTimer)  

Produce a counter token on the output every period seconds

[Dealternate](#std_Dealternate)  

Route tokens to the ports connected to the fan\-out port token in the order given by the argument &#x27;order&#x27;

[Dealternate2](#std_Dealternate2)  

Split token stream into two streams of tokens \(odd and even tokens\)

[Delay](#std_Delay)  

Pass input after a given delay

[Demux](#std_Demux)  

Route tokens to the ports connected to the fan\-out port token given by the argument &#x27;select&#x27; mapping

[Deselect](#std_Deselect)  

Route token from &#x27;case\_true&#x27; or &#x27;case\_false&#x27; to &#x27;data&#x27; port depending on &#x27;select&#x27;

[Dictify](#std_Dictify)  

Collect tokens from many ports on the inport

[Dispatch](#std_Dispatch)  

Dispatch tokens to all connected outports, aiming at keeping all queues equal, i\.e\. the token will end up in the smallest queue at all times\.

[Eval](#std_Eval)  

Perform FUNC\(a, b\) where FUNC is an expression passed as \(a string\) argument\.

[FiniteCounter](#std_FiniteCounter)  

Produce next token in a sequence start, start\+1, \.\.\., start\+steps\-1, EOSToken

[Identity](#std_Identity)  

forward a token unchanged

[Init](#std_Init)  

Insert an initial token \(data\) before passing all others through

[Iterate](#std_Iterate)  

Produce sequence of items by iterating over &#x27;token&#x27;,

[Join](#std_Join)  

Join two streams of tokens

[Mux](#std_Mux)  

Fetch tokens from the fan\-in port corresponding to value at &#x27;select&#x27;

[Random](#std_Random)  

Produce random integer in range \[minimum \.\.\. maximum\]

[RecTimer](#std_RecTimer)  

Pass input after a given delay

[SampleHold](#std_SampleHold)  

Sample &#x27;in&#x27; and hold it internally if &#x27;sample&#x27; input is true, replacing any previous value\.

[Select](#std_Select)  

Route &#x27;data&#x27; token to &#x27;case\_true&#x27; or &#x27;case\_false&#x27; port depending on &#x27;select&#x27;

[Sequencer](#std_Sequencer)  

Interleave incoming tokens with EOS on outport\.

[Stringify](#std_Stringify)  

Consume a token and stringify its value

[Sum](#std_Sum)  

Read a number and compute a cumulative sum

[Switch](#std_Switch)  

Switch data paths depending on &#x27;switch&#x27;

[Terminator](#std_Terminator)  

Acts like a true sink\.

[TokenTimer](#std_TokenTimer)  

Compute the time between &#x27;first&#x27; and &#x27;last&#x27; tokens, print the result and

[Trigger](#std_Trigger)  

Pass on given \_data\_ every \_tick\_ seconds

[Void](#std_Void)  

Acts like a source but will never generate tokens\.


[\[Top\]](#Calvin)

## Module: test <a name="test"></a>

This module organizes actors related to testing of Calvin and is only expected to be available during test\.



### Actors:

[Sink](#test_Sink)  

Write tokens to standard output

[TestProcess](#test_TestProcess)  

This is only intended to be used for testing\.


[\[Top\]](#Calvin)

## Module: text <a name="text"></a>

This module organizes actors related to text processing\.



### Actors:

[Format](#text_Format)  

Format output according to &#x27;fmt&#x27; using dict

[Length](#text_Length)  

Return length of string

[LineJoin](#text_LineJoin)  

Join strings into a text token using delimiter &#x27;delim&#x27; \(defaults to &#x27;\\n&#x27;\)

[Mustache](#text_Mustache)  

Formats string based on template and incoming dictionary

[PrefixString](#text_PrefixString)  

Prepends \&lt;prefix\&gt; to input tokens and passes them to ouput port as strings

[RegexMatch](#text_RegexMatch)  

Apply the regex supplied as argument to the incoming text\.

[Split](#text_Split)  

Split string into list of strings on delimiter &#x27;delim&#x27;\. Consumes delimiter\.

[WordCount](#text_WordCount)  

Count occurances of words in a stream of words\.


[\[Top\]](#Calvin)

## Module: time <a name="time"></a>

Actors related to timing\.



### Actors:

[Datetime](#time_Datetime)  

Return a dictionary with current date and time\.

[StrfTime](#time_StrfTime)  

Return the current time as a string

[Timestamp](#time_Timestamp)  

Return the \(UTC\) time in seconds since Jan 1st 1970


[\[Top\]](#Calvin)

## Module: web <a name="web"></a>

Actors related to timing\.



### Actors:

[OpenWeatherMap](#web_OpenWeatherMap)  

Fetch weather data for given city\.

[Twitter](#web_Twitter)  

Post incoming tokens \(text\) as twitter status


[\[Top\]](#Calvin)

## Actor: chart\.DynamicHBar(max\_req\_in\_progress=5, top\_to\_bottom=False, chart\_param=\{\}, dimension=8) <a name="chart_DynamicHBar"></a>

An actor for creating dynamic horizontal bar charts\.
The chart is generating a dynamic bar chart from accumulated values and labels\.
chart\_param:   Initial settings for the chart specific parameters
dimension:     The number of accumulated values to show simultaneously
top\_to\_bottom: If set to false the new values will roll in bottom instead
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**label** :  
**value** :  

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: chart\.DynamicLine(max\_req\_in\_progress=5, left\_to\_right=False, chart\_param=\{\}, dimension=10) <a name="chart_DynamicLine"></a>

An actor for creating dynamic line charts\.
The chart is generating a dynamic bar chart from accumulated values and labels\.
chart\_param:         Initial settings for the chart specific parameters
dimension:           The number of accumulated values to show simultaneously
left\_to\_right:       If set to false the new values will roll in from right to left
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**label** :  
**value** :  

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: chart\.DynamicVBar(max\_req\_in\_progress=5, left\_to\_right=True, chart\_param=\{\}, dimension=10) <a name="chart_DynamicVBar"></a>

An actor for creating dynamic vertical bar charts\.
The chart is generating a dynamic bar chart from accumulated values and labels\.
chart\_param:         Initial settings for the chart specific parameters
dimension:           The number of accumulated values to show simultaneously
left\_to\_right:       If set to false the new values will roll in from right to left
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**label** :  
**value** :  

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: chart\.Meter(max\_req\_in\_progress=5, chart\_param=\{\}) <a name="chart_Meter"></a>

An actor for creating meter charts with the meter showing latest value
chart\_param: Initial settings for the chart specific parameters
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**value** : value 

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: chart\.StaticHBar(max\_req\_in\_progress=5, chart\_param=\{\}, dimension=8) <a name="chart_StaticHBar"></a>

An actor for creating horizontal bar charts\.
chart\_param:   Initial settings for the chart specific parameters
dimension:     The number of accumulated values to show simultaneously
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**values** : list of values 
**labels** : list of labels 

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: chart\.StaticVBar(max\_req\_in\_progress=5, chart\_param=\{\}, dimension=10) <a name="chart_StaticVBar"></a>

An actor for creating vertical bar charts\.
chart\_param:         Initial settings for the chart specific parameters
dimension:           The number of accumulated values to show simultaneously
max\_req\_in\_progress: Max nbr of async threads for requesting chart images

### Inports:

**values** : list of values 
**labels** : list of labels 

### Outports:

**img** : base64 representation of the chart. After decoding, use from_string()             in the image library to unpack the image. 

[\[Top\]](#Calvin) [\[Module: chart\]](#chart)

## Actor: exception\.ExceptionHandler(replacement=None, replace=False) <a name="exception_ExceptionHandler"></a>

Scan tokens for Exceptions\.
Any non\-exception or EOS is simply passed on\. Exceptions other than EOS are replaced
with an EOS token on the ouput &#x27;token&#x27; port unless optional &#x27;replace&#x27; argument is true,
in which case &#x27;replacement&#x27; argument \(defaults to null\) is produced\.
Any exception \(including EOS\) are produces its reason on the &#x27;status&#x27; output port\.

### Inports:

**token** : any token 

### Outports:

**token** : input token or EOS/replacement on exception 
**status** : reason for any exception tokens encountered (including EOS) 

[\[Top\]](#Calvin) [\[Module: exception\]](#exception)

## Actor: exception\.IsEOS() <a name="exception_IsEOS"></a>

Return &#x27;true&#x27; if token is EOS\-token

### Inports:

**token** : any token 

### Outports:

**status** : &#x27;true&#x27; if input token is EOS-token, false otherwise 

[\[Top\]](#Calvin) [\[Module: exception\]](#exception)

## Actor: io\.Display() <a name="io_Display"></a>

Control a display

### Inports:

**text** : text to display 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.FileReader() <a name="io_FileReader"></a>

Read a file line by line, and send each line as a token on output port

### Inports:

**filename** : File to read. If file doesn&#x27;t exist, an ExceptionToken is produced 

### Outports:

**out** : Each token is a line of text, or EOSToken. 

[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.FileWriter(basename, suffix=&quot;&quot;) <a name="io_FileWriter"></a>

Writes input &#x27;data&#x27; to file &#x27;basename&#x27; \+ some counter \+ &#x27;\.&#x27; \+ suffix
End of stream token changes file

### Inports:

**data** : data 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.GPIOPWM(gpio\_pin, frequency, dutycycle) <a name="io_GPIOPWM"></a>

GPIO pulse width modulation on \&lt;pin\&gt;\.

### Inports:

**dutycycle** : change dutycycle 
**frequency** : change frequency 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.GPIOReader(gpio\_pin, edge, pull) <a name="io_GPIOReader"></a>

Edge triggered GPIO state reader for pin \&lt;pin\&gt;




### Outports:

**state** : 0/1 when low/high edge detected 

[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.GPIOWriter(gpio\_pin) <a name="io_GPIOWriter"></a>

Set state of GPIO pin \&lt;pin\&gt;\.

### Inports:

**state** : 1/0 for state high/low 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.Log(loglevel) <a name="io_Log"></a>

Write data to calvin log using specified loglevel\.
Supported loglevels: INFO, WARNING, ERROR

### Inports:

**data** : data to be logger 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.Print() <a name="io_Print"></a>

Print data to standard out of runtime\. Note that what constitutes standard out varies\.

### Inports:

**token** : data to write 




[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.SerialPort(devicename, baudrate, parity=&quot;N&quot;, bytesize=8, xonxoff=0, rtscts=0, timeout=0, stopbits=1) <a name="io_SerialPort"></a>

Read/write data from serial port\.

### Inports:

**in** : Tokens to write. 

### Outports:

**out** : Tokens read. 

[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: io\.StandardIn() <a name="io_StandardIn"></a>

Reads from Standard IN, and send each read line as a token on output port




### Outports:

**out** : Each token is a line of text, or EOSToken. 

[\[Top\]](#Calvin) [\[Module: io\]](#io)

## Actor: json\.CollectCompleteDict(mapping) <a name="json_CollectCompleteDict"></a>

Collect tokens from token port, forming a dict according to mapping\. Will only produce
a complete dictionary\.

### Inports:

**token** : token (_{&#x27;routing&#x27;: u&#x27;collect-all-tagged&#x27;}_)

### Outports:

**dict** : Collected dictionary according to &#x27;mapping&#x27;  

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.CollectDict(mapping) <a name="json_CollectDict"></a>

Collect tokens from token port, forming a dict according to mapping\. May produce
a partial dictionary\.

### Inports:

**token** : token (_{&#x27;routing&#x27;: u&#x27;collect-any-tagged&#x27;}_)

### Outports:

**dict** : Collected dictionary according to &#x27;mapping&#x27;  

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.Dict(n=1) <a name="json_Dict"></a>

Create a dict
Consume &#x27;n&#x27; key/value pairs to produce a dictionary, &#x27;n&#x27; defaults to 1\.
If &#x27;n&#x27; is zero or negative, consume key/value pairs until EOS encountered
on both input ports\. If EOS is only encountered on one port, produce an execption\.

### Inports:

**key** : key must be string 
**value** : can be any token 

### Outports:

**dict** : dictionary or Exception 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.DispatchDict(mapping) <a name="json_DispatchDict"></a>

Route tokens to the ports connected to the fan\-out port token according to &#x27;mapping&#x27;
For unrecognized mappings tokens are routed to &#x27;default&#x27; port\.

### Inports:

**dict** : dictionary 

### Outports:

**token** : Dispatching tokens to connected ports according to &#x27;mappgin&#x27;  (_{&#x27;routing&#x27;: u&#x27;dispatch-mapped&#x27;}_)
**default** : Default route for unknown token values 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.FromString(exception\_output=None) <a name="json_FromString"></a>

Transform JSON\-formatted string to value
Invalid input will produce an Exception token as output unless another value is supplied
through the optional &#x27;exception\_output&#x27; argument\.
N\.B\. Using &#x27;null&#x27; for &#x27;exception\_output&#x27; will produce an ExceptionToken rather than &#x27;null&#x27;\.

### Inports:

**string** : JSON-formatted string 

### Outports:

**data** : data read from input string 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.GetValue() <a name="json_GetValue"></a>

Extract a value from a container using key/index
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range, or key is not present in dictionary\.

### Inports:

**container** : a dictionary, list or a nested mix of them 
**key** : index (integer), key (string), or a (possibly mixed) list for nested containers 

### Outports:

**value** : value for the key/index/list 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.GetValues() <a name="json_GetValues"></a>

Extract values from a container using list of keys/indices
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range, or key is not present in dictionary\.

### Inports:

**container** : a dictionary, list or a nested mix of them 
**keys** : A list of items to access using index (integer), key (string), or a (possibly mixed) list for nested containers 

### Outports:

**values** : A list of values for the specifiers in keys 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.Items() <a name="json_Items"></a>

Produce all items from a list as a sequence of tokens\.
Produce an exception token if data is not a list\.

### Inports:

**list** : a list 

### Outports:

**item** : items of list in order 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.List(pre\_list=None, post\_list=None, n=1) <a name="json_List"></a>

Create a list\.
Consumes &#x27;n&#x27; tokens  to produce a list, &#x27;n&#x27; defaults to 1\. If &#x27;n&#x27; is zero or negative,
consumes tokens until EOS encountered \(variable list length\)\.
The optional arguments pre\_list and post\_list are used to prepend and extend the list before
delivering the final list\.
Will produce an ExceptionToken if EOS is encountered when n \&gt; 0, or if an ExceptionToken is
encountered regardless of value of &#x27;n&#x27;\.

### Inports:

**item** : items to append to list 

### Outports:

**list** : a list of consumed items 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.SetDefault() <a name="json_SetDefault"></a>

Modify a dictionary part of container if key does not exist \(key must be string\)
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 
**key** : key (string), or a (possibly mixed) list for nested containers 
**value** : default value to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.SetDefaults() <a name="json_SetDefaults"></a>

Modify a dictionary part of container if key does not exist \(key must be string\)
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 
**keys** : A list of keys (string), or a (possibly mixed) list for nested containers (must point to dictionary key) 
**values** : A list of default values to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.SetValue() <a name="json_SetValue"></a>

Modify a container \(list or dictionary\)
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 
**key** : index (integer), key (string), or a (possibly mixed) list for nested containers 
**value** : value to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.SetValues() <a name="json_SetValues"></a>

Modify a container \(list or dictionary\)
If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 
**keys** : A list of indices (integer), keys (string), or a (possibly mixed) list for nested containers 
**values** : A list of values to set for the corresponding keys 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: json\.ToString(exception\_output=None) <a name="json_ToString"></a>

Transform data to JSON\-string
Exception tokens will produce &quot;null&quot; as output unless another value is supplied
through the optional &#x27;exception\_output&#x27; argument\.

### Inports:

**data** : any kind of token 

### Outports:

**string** : JSON-formatted string 

[\[Top\]](#Calvin) [\[Module: json\]](#json)

## Actor: media\.Camera(device=0, width=640, height=480) <a name="media_Camera"></a>

When input trigger goes high fetch image from given device\.

### Inports:

**trigger** : binary input 

### Outports:

**image** : generated image 

[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: media\.FaceDetect() <a name="media_FaceDetect"></a>

Detect faces in a jpg\-image

### Inports:

**image** : Image to analyze 

### Outports:

**faces** : non-zero if face detected 

[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: media\.ImageRenderer(width=640, height=480) <a name="media_ImageRenderer"></a>

Render image\.

### Inports:

**image** : image to render 




[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: media\.IPCamera() <a name="media_IPCamera"></a>

When input trigger goes high, fetch image from given device\.

### Inports:

**trigger** : binary input 

### Outports:

**image** : generated image 
**status** : 200/404/whatever 

[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: media\.MediaPlayer(media\_file) <a name="media_MediaPlayer"></a>

Play media file  \&lt;mediafile\&gt;\.

### Inports:

**play** : Play &lt;mediafile&gt; when True 




[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: media\.Speak() <a name="media_Speak"></a>

Speak token out loud

### Inports:

**token** : any token 




[\[Top\]](#Calvin) [\[Module: media\]](#media)

## Actor: misc\.CalvinDeployerA(control\_uri=None) <a name="misc_CalvinDeployerA"></a>

Deploys a calvin script to a runtime

### Inports:

**control_uri** : a control_uri instead of as argument (connect Void actor if using argument) 
**name** : deployed apps name as string 
**script** : Script as text 
**deploy_info** : deploy_info as text or None 
**status** : Connected from HTTPPost Actor 
**header** : Connected from HTTPPost Actor 
**data** : Connected from HTTPPost Actor 

### Outports:

**app_info** : Application id and placement in dictionary or exception token when failed 
**URL** : Connected to HTTPPost Actor 
**params** : Connected to HTTPPost Actor 
**header** : Connected to HTTPPost Actor 
**data** : Connected to HTTPPost Actor 

[\[Top\]](#Calvin) [\[Module: misc\]](#misc)

## Actor: misc\.ExplicitStateExample() <a name="misc_ExplicitStateExample"></a>

Demonstrate \(and test\) explicit state handling in actors\.
In order to migrate this actor, potentially to non\-python platforms,
we need to explicitly handle set/get state for the custom wrap object\.

### Inports:

**token** : any token 

### Outports:

**token** : a string with input token wrapped in &#x27;(((&#x27; and &#x27;)))&#x27; 

[\[Top\]](#Calvin) [\[Module: misc\]](#misc)

## Actor: net\.BasicAuthHeader() <a name="net_BasicAuthHeader"></a>

Generate Basic Authorization header from username/password

### Inports:

**credential** : JSon with values for &quot;username&quot; and &quot;password&quot; 

### Outports:

**header** : Authorization header 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.HTTPGet() <a name="net_HTTPGet"></a>

Get contents of URL

### Inports:

**URL** : URL to get 
**params** : Optional parameters to request as a JSON dictionary 
**header** : JSON dictionary with headers to include in request 

### Outports:

**status** : 200/404/whatever 
**header** : JSON dictionary of incoming headers 
**data** : body of request 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.HTTPPost() <a name="net_HTTPPost"></a>

POST data to URL, retrieving reply

### Inports:

**URL** : URL to post to 
**params** : Optional parameters to request as a JSON dictionary 
**header** : JSON dictionary with headers to include in request 
**data** : data to send to URL 

### Outports:

**status** : 200/404/whatever 
**header** : JSON dictionary of incoming headers 
**data** : body of request 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.HTTPPut() <a name="net_HTTPPut"></a>

PUT data to URL, retrieving reply

### Inports:

**URL** : URL to get 
**params** : Optional parameters to request as a JSON dictionary 
**header** : JSON dictionary with headers to include in request 
**data** : data to send to URL 

### Outports:

**status** : 200/404/whatever 
**header** : JSON dictionary of incoming headers 
**data** : body of request 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.LWM2MRead(uri) <a name="net_LWM2MRead"></a>

Read value of LWM2M device via a LWM2M server\.
Argument \`uri\` includes the resource path, e\.g\.
\&lt;host\&gt;:\&lt;port\&gt;/api/clients/\&lt;client\&gt;/3303/0/5700

### Inports:

**trigger** : any token to trigger reading 

### Outports:

**status** : 200/404/whatever 
**data** : response value or null on error 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.MQTTPublisher(host, port, settings) <a name="net_MQTTPublisher"></a>

Publish all incoming messages to given broker&quot;
Arguments:
host: \&lt;ip/name of of mqtt broker\&gt;,
port: \&lt;port to use on mqtt broker\&gt;,
Settings is a dictionary with optional arguments:
\{
&quot;ca\-cert\-file&quot;: \&lt;ca certificate file\&gt;,
&quot;verify\-hostname&quot;: \&lt;False iff hostname in cert should not be verified\&gt;,
&quot;client\-cert\-file&quot; : \&lt;client certificate file\&gt;,
&quot;client\-key\-file&quot; : \&lt;client key file\&gt;,
&quot;username&quot;: \&lt;self explanatory\&gt;,
&quot;password&quot;: \&lt;self explanatory\&gt;,
&quot;will\-topic&quot; : \&lt;topic of mqtt will\&gt;
&quot;will\-payload&quot; : \&lt;payload of mqtt will\&gt;
\}

### Inports:

**topic** : topic of message 
**payload** : payload of message 




[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.MQTTSubscriber(host, port, topics, settings) <a name="net_MQTTSubscriber"></a>

Subscribe to given topics \(list of mqtt \), output messages on message\-port
Arguments:
host: \&lt;ip/name of mqtt broker\&gt;,
port: \&lt;port to use on mqtt broker\&gt;,
topics: \&lt;list of topics to subscribe to\&gt;
settings is a dictionary with optional arguments :
&quot;ca\-cert\-file&quot;: \&lt;ca certificate file\&gt;,
&quot;verify\-hostname&quot;: \&lt;False iff hostname in cert should not be verified\&gt;,
&quot;client\-cert\-file&quot; : \&lt;client certificate file\&gt;,
&quot;client\-key\-file&quot; : \&lt;client key file\&gt;,
&quot;username&quot;: \&lt;self explanatory\&gt;,
&quot;password&quot;: \&lt;self explanatory\&gt;,
&quot;will\-topic&quot; : \&lt;topic of mqtt will\&gt;
&quot;will\-payload&quot; : \&lt;payload of mqtt will\&gt;




### Outports:

**message** : dictionary {&quot;topic&quot;: &lt;topic&gt;, &quot;payload&quot;: &lt;payload&gt;} 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.OPCUAPoller(endpoint, interval, nodeids) <a name="net_OPCUAPoller"></a>

An OPCUA Client\. Connects to given OPCUA server and polls given node id&#x27;s at given interval
nodeids are of the form ns=\&lt;\#\&gt;;s=\&lt;string\&gt;




### Outports:

**variable** : { 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.OPCUASubscriber(endpoint, nodeids) <a name="net_OPCUASubscriber"></a>

An OPCUA Client\. Connects to given OPCUA server and sets up subscriptions for given node id&#x27;s
nodeids are of the form ns=\&lt;\#\&gt;;s=\&lt;string\&gt;




### Outports:

**variable** : { 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.SimpleUDP(address, port) <a name="net_SimpleUDP"></a>

Send all incoming tokens to given address/port over UDP

### Inports:

**data** : Each received token will be sent to address set via control port 




[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.TCPClient(delimiter=&quot;\\r\\n&quot;, mode=&quot;delimiter&quot;) <a name="net_TCPClient"></a>

Etablish a TCP connection and forward all tokens\.
Any recevied data on the TCP connection is forwarded according to protocol\.

### Inports:

**data_in** : Each received token will be sent out through the TCP connection. 
**control_in** : Each z&lt;a token will be sent out through the TCP connection. 

### Outports:

**data_out** : Data received on the TCP connection will be sent as tokens. 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.TCPServer(delimiter=&quot;\\r\\n&quot;, max\_length=8192, mode=&quot;line&quot;) <a name="net_TCPServer"></a>

Etablish a TCP connection and forward all tokens except EOST on this connection\.
Any recevied data on the TCP connection is forwarded according to either Line mode or Raw mode\.

### Inports:

**host** : The host name as a string 
**port** : The port number 
**handle** : A handle to the connection for which the data is meant. 
**token** : Each received token will be sent to the client matching the handle. 

### Outports:

**handle** : A handle to the connection from which the data was received. 
**token** : Data received on the TCP connection will be sent as tokens. 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.UDPListener() <a name="net_UDPListener"></a>

Listen for UDP messages on a given port\.
Control port takes control commands of the form \(uri only applicable for connect\.\)
\{
&quot;command&quot; : &quot;connect&quot;/&quot;disconnect&quot;,
&quot;uri&quot;: &quot;udp://\&lt;ipv4 address\&gt;:\&lt;port\&gt;&quot;
\}

### Inports:

**control_in** : JSON containing host &amp; port to listen to. 

### Outports:

**data_out** : Data received on the UDP port will be sent as tokens. 

[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: net\.UDPSender() <a name="net_UDPSender"></a>

Send all incoming tokens to given address/port over UDP
Control port takes control commands of the form \(uri only applicable for connect\.\)
\{
&quot;command&quot; : &quot;connect&quot;/&quot;disconnect&quot;,
&quot;uri&quot;: &quot;udp://\&lt;address\&gt;:\&lt;port\&gt;&quot;
\}

### Inports:

**data_in** : Each received token will be sent to address set via control port 
**control_in** : Control port 




[\[Top\]](#Calvin) [\[Module: net\]](#net)

## Actor: sensor\.Distance(frequency) <a name="sensor_Distance"></a>

Measure distance\. Takes the frequency of measurements, in Hz, as input\.




### Outports:

**meters** : Measured distance, in meters 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.EnclosureCPUTemperature(servers) <a name="sensor_EnclosureCPUTemperature"></a>

Read CPU temperature of servers in an enclosure




### Outports:

**temperatures** : dict of the form {&quot;server-n&quot;: temp | 1 &lt;= n &lt;= 16 } 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.EnclosureFanSpeed(fans) <a name="sensor_EnclosureFanSpeed"></a>

Read fan speeds of enclosure




### Outports:

**rpms** : rpm values for fans in enclosure (as dict) 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.EnclosurePowerUsage(power\_supplies) <a name="sensor_EnclosurePowerUsage"></a>

Read PowerUsage of enclosure




### Outports:

**watts** : wattage values for powersupplies in enclosure (as dict) 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.EnclosureRoomTemperature() <a name="sensor_EnclosureRoomTemperature"></a>

Read Room temperature of enclosure




### Outports:

**centigrade** : temperature around enclosure 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.Humidity() <a name="sensor_Humidity"></a>

Read Humidity when told to

### Inports:

**measure** : Triggers a temperature reading 

### Outports:

**percent** : The measured humidity in percent 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.KubectlCpuUsage() <a name="sensor_KubectlCpuUsage"></a>

Get cpu usage of Kubernetes cluster




### Outports:

**usage** : cpu usage in millicores 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.KubectlMemUsage() <a name="sensor_KubectlMemUsage"></a>

Get mem usage of Kubernetes cluster




### Outports:

**usage** : mem usage in bytes 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.RFIDReader() <a name="sensor_RFIDReader"></a>

RFIDReader \- read MIFare Classic/ultralight when present, write incoming data to it\.

### Inports:

**data** : {&quot;data&quot;: &lt;data&gt;} 

### Outports:

**data** : {&quot;cardno&quot;: uid, &quot;data&quot;: &lt;data&gt;, &quot;timestamp&quot;: &lt;timestamp&gt;} 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.RotaryEncoder() <a name="sensor_RotaryEncoder"></a>

Read a knob to see which way it turned\.




### Outports:

**direction** : clockwise or anti-clockwise 
**button** : True if button was pressed 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: sensor\.Temperature() <a name="sensor_Temperature"></a>

Read temperature when told to

### Inports:

**measure** : Triggers a temperature reading 

### Outports:

**centigrade** : The measured temperature in centigrade 

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)

## Actor: std\.Alternate(order) <a name="std_Alternate"></a>

Fetch tokens from the fan\-in port in the order given by the argument &#x27;order&#x27;

### Inports:

**token** : incoming tokens from connected ports in order (_{&#x27;routing&#x27;: u&#x27;collect-all-tagged&#x27;}_)

### Outports:

**token** : tokens collected from ports as given by order 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Alternate2() <a name="std_Alternate2"></a>

Alternating between two streams of tokens

### Inports:

**token_1** : first token stream 
**token_2** : second token stream 

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Alternate3() <a name="std_Alternate3"></a>

Alternating between three streams of tokens

### Inports:

**token_1** : first token stream 
**token_2** : second token stream 
**token_3** : third token stream 

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Burn(duration=0\.1, dump=False) <a name="std_Burn"></a>

forward a token unchanged and Burns cycles

### Inports:

**token** : a token 

### Outports:

**token** : the same token 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.ClassicDelay(delay=0\.1) <a name="std_ClassicDelay"></a>

After first token, pass on token once every &#x27;delay&#x27; seconds\.

### Inports:

**token** : anything 

### Outports:

**token** : anything 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Collect() <a name="std_Collect"></a>

Collect tokens from many ports on the inport

### Inports:

**token** : collecting token stream (_{&#x27;routing&#x27;: u&#x27;collect-unordered&#x27;}_)

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Compare(op) <a name="std_Compare"></a>

Perform a OP b where OP is the comparison operator passed as \(a string\) argument\.
Allowed values for OP are:
=, \&lt;, \&gt;, \&lt;=, \&gt;=, \!=

### Inports:

**a** : a token 
**b** : a token 

### Outports:

**result** : true or false according to result of &#x27;a&#x27; OP &#x27;b&#x27; 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Compute(op) <a name="std_Compute"></a>

Perform a OP b where OP is the operator passed as \(a string\) argument\.
Allowed values for OP are:
\+, \-, \*, /, div \(integer division\), mod \(modulo\)

### Inports:

**a** : a token 
**b** : a token 

### Outports:

**result** : result of &#x27;a&#x27; OP &#x27;b&#x27; 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Constant(data, dump=False, n=1) <a name="std_Constant"></a>

Send predetermined data on output\.




### Outports:

**token** : Some data 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Constantify(constant) <a name="std_Constantify"></a>

Consume a token and produce a constant

### Inports:

**in** :  

### Outports:

**out** :  

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Counter() <a name="std_Counter"></a>

Produce next integer in a sequence 1,2,3,\.\.\.




### Outports:

**integer** : Integer 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.CountTimer(start=1, sleep=0\.1, steps=9223372036854775807) <a name="std_CountTimer"></a>

Produce a counter token on the output every period seconds
and for steps times, using a timer\.




### Outports:

**integer** : Integer counter 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Dealternate(order) <a name="std_Dealternate"></a>

Route tokens to the ports connected to the fan\-out port token in the order given by the argument &#x27;order&#x27;

### Inports:

**token** : Any token 

### Outports:

**token** : Dispatching tokens to connected ports in order (_{&#x27;routing&#x27;: u&#x27;dispatch-ordered&#x27;}_)

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Dealternate2() <a name="std_Dealternate2"></a>

Split token stream into two streams of tokens \(odd and even tokens\)

### Inports:

**token** : incoming token stream 

### Outports:

**token_1** : first token stream 
**token_2** : second token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Delay(delay=0\.1) <a name="std_Delay"></a>

Pass input after a given delay

### Inports:

**token** : anything 

### Outports:

**token** : anything 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Demux(select) <a name="std_Demux"></a>

Route tokens to the ports connected to the fan\-out port token given by the argument &#x27;select&#x27; mapping
For values of the &#x27;select&#x27; token not present in select mapping tokens are routed to &#x27;default&#x27; port\.

### Inports:

**token** : Any token 
**select** : Route &#x27;token&#x27; accordingly 

### Outports:

**token** : Dispatching tokens to connected ports according to &#x27;select&#x27; token value (_{&#x27;routing&#x27;: u&#x27;dispatch-mapped&#x27;}_)
**default** : Default route for unknown &#x27;select&#x27; token values 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Deselect() <a name="std_Deselect"></a>

Route token from &#x27;case\_true&#x27; or &#x27;case\_false&#x27; to &#x27;data&#x27; port depending on &#x27;select&#x27;
Deselect assumes &#x27;false&#x27; or &#x27;true&#x27; as input, values outside that
range will default to &#x27;case\_false&#x27;\.

### Inports:

**case_false** : Token to output &#x27;data&#x27; if select token is &#x27;false&#x27; 
**case_true** : Token to output &#x27;data&#x27; if select token is &#x27;true&#x27; 
**select** : Select which inport will propagate to &#x27;data&#x27; port 

### Outports:

**data** : Token from &#x27;case_true&#x27; or &#x27;case_false&#x27; port 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Dictify(key\_to\_port) <a name="std_Dictify"></a>

Collect tokens from many ports on the inport

### Inports:

**token** : collecting token stream (_{&#x27;routing&#x27;: [u&#x27;collect-any-tagged&#x27;, u&#x27;collect-all-tagged&#x27;]}_)

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Dispatch() <a name="std_Dispatch"></a>

Dispatch tokens to all connected outports, aiming at keeping all queues equal, i\.e\. the token will end up in the smallest queue at all times\.

### Inports:

**token** : incoming token stream 

### Outports:

**token** : outgoing token stream (_{&#x27;routing&#x27;: u&#x27;balanced&#x27;}_)

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Eval(op) <a name="std_Eval"></a>

Perform FUNC\(a, b\) where FUNC is an expression passed as \(a string\) argument\.

### Inports:

**a** : a number 
**b** : a number 

### Outports:

**result** : result of FUNC(a, b) 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.FiniteCounter(start=0, replicate\_mult=False, repeat=False, steps=9223372036854775807, stopped=False) <a name="std_FiniteCounter"></a>

Produce next token in a sequence start, start\+1, \.\.\., start\+steps\-1, EOSToken
If repeat is True will repeat sequence




### Outports:

**integer** : Integer 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Identity(dump=False) <a name="std_Identity"></a>

forward a token unchanged

### Inports:

**token** : a token 

### Outports:

**token** : the same token 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Init(data) <a name="std_Init"></a>

Insert an initial token \(data\) before passing all others through

### Inports:

**in** : Any token 

### Outports:

**out** : Data given as parameter followed by data from in port 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Iterate() <a name="std_Iterate"></a>

Produce sequence of items by iterating over &#x27;token&#x27;,
or simply pass &#x27;token&#x27; along if not iterable \(i\.e\. list, dict, or string\)
N\.B\. Empty iterables produces a &#x27;null&#x27; token\.
FIXME: Is &#x27;null&#x27; production the right thing? Exception? Nothing?

### Inports:

**token** : any token 

### Outports:

**item** : item (or value if input is dictionary) 
**index** : index of item (or key if input is dictionary) 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Join() <a name="std_Join"></a>

Join two streams of tokens

### Inports:

**token_1** : first token stream 
**token_2** : second token stream 

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Mux(mapping) <a name="std_Mux"></a>

Fetch tokens from the fan\-in port corresponding to value at &#x27;select&#x27;

### Inports:

**token** : incoming tokens from connected ports to select from (_{&#x27;routing&#x27;: u&#x27;collect-all-tagged&#x27;}_)
**select** : key to select among incoming values 

### Outports:

**token** : token selected as given by select 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Random(minimum, maximum) <a name="std_Random"></a>

Produce random integer in range \[minimum \.\.\. maximum\]

### Inports:

**trigger** : Any token 

### Outports:

**integer** : Random integer in range [minimum ... maximum] 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.RecTimer(delay=0\.1) <a name="std_RecTimer"></a>

Pass input after a given delay

### Inports:

**token** : anything 

### Outports:

**token** : anything 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.SampleHold(default=None) <a name="std_SampleHold"></a>

Sample &#x27;in&#x27; and hold it internally if &#x27;sample&#x27; input is true, replacing any previous value\.
Produce the held token on the &#x27;out&#x27; port regardless of wether &#x27;sample&#x27; is true or false\.
Assumes &#x27;false&#x27; or &#x27;true&#x27; as input to &#x27;sample&#x27;, other values are considered &#x27;false&#x27;\.

### Inports:

**sample** : Sample &#x27;in&#x27; if true. 
**in** : A token 

### Outports:

**out** : The currently held token, or the &#x27;default&#x27; argument if not sampled yet. 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Select() <a name="std_Select"></a>

Route &#x27;data&#x27; token to &#x27;case\_true&#x27; or &#x27;case\_false&#x27; port depending on &#x27;select&#x27;
Select assumes false or true as input, values outside that
range will default to &#x27;case\_false&#x27;\.

### Inports:

**select** : Select output for token on &#x27;data&#x27; port 
**data** : Token to send to &#x27;case_true&#x27; or &#x27;case_false&#x27; port 

### Outports:

**case_false** : Token from input &#x27;data&#x27; if select token is false 
**case_true** : Token from input &#x27;data&#x27; if select token is true 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Sequencer() <a name="std_Sequencer"></a>

Interleave incoming tokens with EOS on outport\.

### Inports:

**data_in** : Tokens, any kind. 

### Outports:

**data_out** : Tokens seen on input, interleaved with EOS 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Stringify(encoding=None) <a name="std_Stringify"></a>

Consume a token and stringify its value

### Inports:

**in** :  

### Outports:

**out** :  

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Sum() <a name="std_Sum"></a>

Read a number and compute a cumulative sum

### Inports:

**integer** : Number 

### Outports:

**integer** : Cumulative sum 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Switch() <a name="std_Switch"></a>

Switch data paths depending on &#x27;switch&#x27;
Switch assumes &#x27;false&#x27; or &#x27;true&#x27; as input to &#x27;switch&#x27;, other values are considered &#x27;false&#x27;\.

### Inports:

**switch** : Switch data paths a-&gt;b, b-&gt;a if &#x27;true, else a-&gt;a, b-&gt;b 
**a** : token 
**b** : token 

### Outports:

**a** : token 
**b** : token 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Terminator() <a name="std_Terminator"></a>

Acts like a true sink\.
This behaviour is useful if an actor produces outputs that will never be used
in a particular application\. Because of how the runtime works, all output
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.

### Inports:

**void** : A port that will consume tokens 




[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.TokenTimer(first, last) <a name="std_TokenTimer"></a>

Compute the time between &#x27;first&#x27; and &#x27;last&#x27; tokens, print the result and
raise an Exception\. Testing use only\.

### Inports:

**token** : token 




[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Trigger(tick, data) <a name="std_Trigger"></a>

Pass on given \_data\_ every \_tick\_ seconds




### Outports:

**data** : given data 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: std\.Void() <a name="std_Void"></a>

Acts like a source but will never generate tokens\.
This behaviour is useful if an actor has inputs that will never be used
in a particular application\. Because of how the runtime works, all input
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.




### Outports:

**void** : A port that will never produce tokens 

[\[Top\]](#Calvin) [\[Module: std\]](#std)

## Actor: test\.Sink(store\_tokens=False, active=True, quiet=False) <a name="test_Sink"></a>

Write tokens to standard output

### Inports:

**token** : Any token 




[\[Top\]](#Calvin) [\[Module: test\]](#test)

## Actor: test\.TestProcess(eval\_str, replicate\_str=None, dump=False, kwargs=None) <a name="test_TestProcess"></a>

This is only intended to be used for testing\.
Perform processing on input token and send out\.

### Inports:

**data** : a token 

### Outports:

**result** : result of processing 

[\[Top\]](#Calvin) [\[Module: test\]](#test)

## Actor: text\.Format(fmt) <a name="text_Format"></a>

Format output according to &#x27;fmt&#x27; using dict
Format string uses &quot;\{access\.key\.path\}&quot; to access dict

### Inports:

**dict** :  

### Outports:

**text** : Formatted string 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.Length() <a name="text_Length"></a>

Return length of string

### Inports:

**string** : arbitrary string 

### Outports:

**length** :  

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.LineJoin(delim=&quot;\\n&quot;) <a name="text_LineJoin"></a>

Join strings into a text token using delimiter &#x27;delim&#x27; \(defaults to &#x27;\\n&#x27;\)
Consume consecutive strings until an end\-of\-stream \(EOSToken\) is received,
which triggers an output of the joined lines\. After receiving the EOFToken,
the LineJoin is reset and ready for new lines to join\.

### Inports:

**line** : arbitrary string 

### Outports:

**text** : strings joined by 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.Mustache(fmt) <a name="text_Mustache"></a>

Formats string based on template and incoming dictionary
Format string uses &quot;\{\{access\.key\.path\}\}&quot; to access dict
Also refer to Mustache documentation \(http://mustache\.github\.io/\)

### Inports:

**dict** :  

### Outports:

**text** : formatted string 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.PrefixString(prefix=&quot;\-&quot;) <a name="text_PrefixString"></a>

Prepends \&lt;prefix\&gt; to input tokens and passes them to ouput port as strings

### Inports:

**in** : Text token 

### Outports:

**out** : Prefixed text token 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.RegexMatch(regex) <a name="text_RegexMatch"></a>

Apply the regex supplied as argument to the incoming text\.
If the regex matches, the text is routed to the &#x27;match&#x27; output,
otherwise it is routed to the &#x27;no\_match&#x27; output\.
If a \(single\) capture group is present, the captured result will
be routed to &#x27;match&#x27; instead of the full match, but it the match
fails, the full input text will be routed to &#x27;no\_match&#x27; just as
if no capture group was present\. Any additional capture groups
will be ignored\.

### Inports:

**text** : text to match 

### Outports:

**match** : matching text or capture if capture group present 
**no_match** : input text if match fails 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.Split(delim) <a name="text_Split"></a>

Split string into list of strings on delimiter &#x27;delim&#x27;\. Consumes delimiter\.

### Inports:

**text** : arbitrary string 

### Outports:

**lines** : list of strings 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: text\.WordCount() <a name="text_WordCount"></a>

Count occurances of words in a stream of words\.

### Inports:

**in** : a word 

### Outports:

**out** : count for each word 

[\[Top\]](#Calvin) [\[Module: text\]](#text)

## Actor: time\.Datetime() <a name="time_Datetime"></a>

Return a dictionary with current date and time\.
The dictionary contains entries for:
century, year, month, day, hour, minute, second, timezone

### Inports:

**trigger** : any token 

### Outports:

**datetime** : dictionary 

[\[Top\]](#Calvin) [\[Module: time\]](#time)

## Actor: time\.StrfTime(formating) <a name="time_StrfTime"></a>

Return the current time as a string
Detailed information

### Inports:

**trigger** : any token 

### Outports:

**timestamp** : a string on the choosen format 

[\[Top\]](#Calvin) [\[Module: time\]](#time)

## Actor: time\.Timestamp() <a name="time_Timestamp"></a>

Return the \(UTC\) time in seconds since Jan 1st 1970
Detailed information

### Inports:

**trigger** : any token 

### Outports:

**timestamp** : floating point number 

[\[Top\]](#Calvin) [\[Module: time\]](#time)

## Actor: web\.OpenWeatherMap() <a name="web_OpenWeatherMap"></a>

Fetch weather data for given city\.

### Inports:

**city** : city to get 

### Outports:

**status** : 200/404/whatever 
**forecast** : json with requested data 

[\[Top\]](#Calvin) [\[Module: web\]](#web)

## Actor: web\.Twitter() <a name="web_Twitter"></a>

Post incoming tokens \(text\) as twitter status

### Inports:

**status** : A string 




[\[Top\]](#Calvin) [\[Module: web\]](#web)

