## Module: Calvin <a name="Calvin"></a>

Documentation for actors included in the latest release\.

### Modules:

[**context**](#context) : Access to information about the current context

[**data**](#data) : Actors for data stream handling

[**exception**](#exception) : This module provides actors related to exception handling\.

[**flow**](#flow) : This module provides actors related to handling of data flow\.

[**io**](#io) : This module organizes actors related to input and output\.

[**json**](#json) : This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

[**kappa**](#kappa) : Helper actors for Calvin Kappa\. Should only be used by trained professionals\.

[**math**](#math) : A collection of \(simple\) mathematical operations and functions

[**media**](#media) : This module provides actors related to media objects/functions\.

[**misc**](#misc) : This module organizes actors that cannot easily be categorized\.

[**net**](#net) : This module provides actors related to network access\.

[**sensor**](#sensor) : Actors related to sensors and other hardware

[**std**](#std) : This module organizes actors related to standard operations and is expected to be available anywhere\.

[**test**](#test) : This module organizes actors related to testing of Calvin and is only expected to be available during test\.

[**text**](#text) : This module organizes actors related to text processing\.

[**time**](#time) : Actors related to timing\.

[**web**](#web) : This module provides actors related to web services\.

[\[Top\]](#Calvin)
***
## Module: context <a name="context"></a>

Access to information about the current context

### Actors:

[**PublicAttribute**](#context_PublicAttribute) : Fetch given public attribute of runtime given as a section\.subsection\.subsubsection

[**RuntimeName**](#context_RuntimeName) : Get name of current runtime

[**RegistryAttribute**](#context_RegistryAttribute) : Fetch given registry attribute of runtime given as a section\.subsection\.subsubsection\. Will only work for locally known attributes\.

[\[Top\]](#Calvin)
***
## Module: data <a name="data"></a>

Actors for data stream handling

### Actors:

[**Sink**](#data_Sink) : Data sink \- usually some form of permanent storage

[**Source**](#data_Source) : Data source\.

[**PersistentBuffer**](#data_PersistentBuffer) : Buffer data to file \(when necessary\.\)

[\[Top\]](#Calvin)
***
## Module: exception <a name="exception"></a>

This module provides actors related to exception handling\.

A common case of exception is end\-of\-stream \(EOS\) that indicates that the source cannot produce anymore tokens, e\.g\. when a file reader reaches the end of the file\.
Depending the application, this may or may not indicated that the process has completed execution, on possible scenario is that a file reader will start reading another file after reaching the end of a first file\. It is up to the application developer to decide how to interpret EOS tokens\.

Another common use of EOS tokens is to create lists and dictionaries with varying number of members, see docs for module 'json', in particular 'json\.List' and 'json\.Dict'\.

### Actors:

[**IsEOS**](#exception_IsEOS) : Return 'true' if token is EOS\-token

[**ExceptionHandler**](#exception_ExceptionHandler) : Scan tokens for Exceptions\.

[\[Top\]](#Calvin)
***
## Module: flow <a name="flow"></a>

This module provides actors related to handling of data flow\.

### Actors:

[**Alternate2**](#flow_Alternate2) : Alternating between two streams of tokens

[**Collect**](#flow_Collect) : Collect tokens from many ports on the inport

[**CollectCompleteDict**](#flow_CollectCompleteDict) : Collect tokens from token port, forming a dict according to mapping\. Will only produce

[**DispatchDict**](#flow_DispatchDict) : Route tokens to the ports connected to the fan\-out port token according to 'mapping'

[**Alternate**](#flow_Alternate) : Fetch tokens from the fan\-in port in the order given by the argument 'order'

[**Terminator**](#flow_Terminator) : Acts like a true sink\.

[**Dispatch**](#flow_Dispatch) : Dispatch tokens to all connected outports, aiming at keeping all queues equal, i\.e\. the token will end up in the smallest queue at all times\.

[**Bool**](#flow_Bool) : Any token on the inport will be tested for truth value\.

[**Void**](#flow_Void) : Acts like a source but will never generate tokens\.

[**CollectDict**](#flow_CollectDict) : Collect tokens from token port, forming a dict according to mapping\. May produce

[**Join**](#flow_Join) : Join two streams of tokens\. Deprecated\.

[**Switch**](#flow_Switch) : Switch data paths depending on 'switch'

[**Deselect**](#flow_Deselect) : Route token from 'case\_true' or 'case\_false' to 'data' port depending on 'select'

[**Dealternate2**](#flow_Dealternate2) : Split token stream into two streams of tokens \(odd and even tokens\)

[**Select**](#flow_Select) : Route 'data' token to 'case\_true' or 'case\_false' port depending on 'select'

[**Init**](#flow_Init) : Insert an initial token \(data\) before passing all others through

[**Dealternate**](#flow_Dealternate) : Route tokens to the ports connected to the fan\-out port token in the order given by the argument 'order'

[\[Top\]](#Calvin)
***
## Module: io <a name="io"></a>

This module organizes actors related to input and output\.

### Actors:

[**DigitalIn**](#io_DigitalIn) : Edge triggered digital input in runtime\-defined pin\.

[**PWM**](#io_PWM) : Pulse width modulation on runtime\-defined pin\.

[**Light**](#io_Light) : Set state of a light \(e\.g\. an LED or a lightbulb\)

[**Log**](#io_Log) : Write data to calvin log using specified loglevel\.

[**StandardIn**](#io_StandardIn) : Reads from Standard IN, and send each read line as a token on output port

[**TiltSwitch**](#io_TiltSwitch) : React to changes in a TiltSwitch\.

[**Buzzer**](#io_Buzzer) : Buzz

[**Switch**](#io_Switch) : Creates a on/off switch\.

[**Button**](#io_Button) : Handle a button and trigger on state changes\.

[**Print**](#io_Print) : Print data to standard out of runtime\. Note that what constitutes standard out varies\.

[**DigitalOut**](#io_DigitalOut) : Set runtime defined\-pin to inport state\.

[**Knob**](#io_Knob) : Read a knob to see which way it turned\.

[**ServoMotor**](#io_ServoMotor) : Rotate servo given degrees\.

[**LogError**](#io_LogError) : Write data to system log at loglevel "Error"

[**FileReader**](#io_FileReader) : Read a file line by line, and send each line as a token on output port

[**LogInfo**](#io_LogInfo) : Write data to system log at loglevel "INFO"

[**FileWriter**](#io_FileWriter) : Writes input 'data' to file 'basename' \+ some counter \+ '\.' \+ suffix

[**LogWarning**](#io_LogWarning) : Write data to system log at loglevel "warning"

[\[Top\]](#Calvin)
***
## Module: json <a name="json"></a>

This module provides container types List and Dict, accessors, and methods for reading and writing JSON formatted strings\.

### Actors:

[**SetValues**](#json_SetValues) : Modify a container \(list or dictionary\)

[**List**](#json_List) : Create a list\.

[**SetDefaults**](#json_SetDefaults) : Modify a dictionary part of container if key does not exist \(key must be string\)

[**SetDefault**](#json_SetDefault) : Modify a dictionary part of container if key does not exist \(key must be string\)

[**GetValues**](#json_GetValues) : Extract values from a container using list of keys/indices

[**ToString**](#json_ToString) : Transform data to JSON\-string

[**GetValue**](#json_GetValue) : Extract a value from a container using key/index

[**Dict**](#json_Dict) : Create a dict

[**FromString**](#json_FromString) : Transform JSON\-formatted string to value

[**SetValue**](#json_SetValue) : Modify a container \(list or dictionary\)

[**Items**](#json_Items) : Produce all items from a list as a sequence of tokens\.

[\[Top\]](#Calvin)
***
## Module: kappa <a name="kappa"></a>

Helper actors for Calvin Kappa\. Should only be used by trained professionals\.

### Actors:

[**Sink**](#kappa_Sink) : Sink for kappa results\. Parameter buffer\_size determines maximum number of items to hold

[**Source**](#kappa_Source) : Load up tokens for a kappa

[\[Top\]](#Calvin)
***
## Module: math <a name="math"></a>

A collection of \(simple\) mathematical operations and functions

### Actors:

[**RandomInteger**](#math_RandomInteger) : Produce random integer in range \[lower \.\.\. upper\-1\]

[**RandomNumber**](#math_RandomNumber) : Produce random number \(floating point\) in range \[lower \.\.\. upper\)

[**Evaluate**](#math_Evaluate) : Evaluate arithmetic expression 'expr' with two arguments, passed as \(a string\) argument\.

[**Compute**](#math_Compute) : Perform a OP b where OP is the operator passed as \(a string\) argument\.

[\[Top\]](#Calvin)
***
## Module: media <a name="media"></a>

This module provides actors related to media objects/functions\.

### Actors:

[**ImageSource**](#media_ImageSource) : When token on input, get an image\.

[**Bell**](#media_Bell) : Triggers a audible or visible bell \(runtime dependent\)\.

[**FaceCounter**](#media_FaceCounter) : Counts faces in a base64 encoded jpg image

[**ObjectCounter**](#media_ObjectCounter) : Counts objects in a base64 encoded jpg image

[**ObjectFinder**](#media_ObjectFinder) : Finds and marks objects in a base64 encoded jpg image function

[**PlayAudio**](#media_PlayAudio) : Play audio file  \<audiofile\>\.

[**ImageSink**](#media_ImageSink) : Incoming tokens, as base64 endoded images, sent to renderer\.

[**FaceFinder**](#media_FaceFinder) : Finds and marks faces in a base64 encoded jpg image function

[\[Top\]](#Calvin)
***
## Module: misc <a name="misc"></a>

This module organizes actors that cannot easily be categorized\.

### Actors:

[**ExplicitStateExample**](#misc_ExplicitStateExample) : Demonstrate \(and test\) explicit state handling in actors\.

[\[Top\]](#Calvin)
***
## Module: net <a name="net"></a>

This module provides actors related to network access\.

### Actors:

[**HTTPPutS**](#net_HTTPPutS) : HTTP method PUT

[**UDPListener**](#net_UDPListener) : Listen for UDP messages on a given port\.

[**HTTPGet**](#net_HTTPGet) : Get contents of URL

[**HTTPPost**](#net_HTTPPost) : Post data to URL

[**SimpleUDPSender**](#net_SimpleUDPSender) : Send all incoming tokens to given address/port over UDP

[**HTTPGetS**](#net_HTTPGetS) : HTTP method GET

[**UDPSender**](#net_UDPSender) : Send all incoming tokens to given address/port over UDP

[**HTTPDeleteS**](#net_HTTPDeleteS) : HTTP method DELETE

[**HTTPDelete**](#net_HTTPDelete) : Send delete to URL

[**SimpleUDPListener**](#net_SimpleUDPListener) : Listen for UDP messages on a given port\. Address is of the form "ip:port" \(note: ip is ipv4\)

[**BasicAuthHeader**](#net_BasicAuthHeader) : Generate Basic Authorization header from username/password

[**TCPServer**](#net_TCPServer) : Etablish a TCP connection and forward all tokens except EOST on this connection\.

[**MQTTSubscriber**](#net_MQTTSubscriber) : Subscribe to given topics \(list of mqtt \), output messages on message\-port

[**MQTTPublisher**](#net_MQTTPublisher) : Publish all incoming messages to given broker"

[**HTTPPostS**](#net_HTTPPostS) : HTTP method POST

[**HTTPPut**](#net_HTTPPut) : Post data to URL

[**TCPClient**](#net_TCPClient) : Etablish a TCP connection and forward all tokens\.

[\[Top\]](#Calvin)
***
## Module: sensor <a name="sensor"></a>

Actors related to sensors and other hardware

### Actors:

[**TriggeredTemperature**](#sensor_TriggeredTemperature) : Measure temperature\.

[**LightBreaker**](#sensor_LightBreaker) : React to changes in a sensor\.

[**TriggeredRelativeHumidity**](#sensor_TriggeredRelativeHumidity) : Read Relative Humidity when told to\.

[**Gyroscope**](#sensor_Gyroscope) : Measure the rotation\. Takes the period of measurements, in microseconds, as input\.

[**Temperature**](#sensor_Temperature) : Measure temperature\. Takes the period of measurements, in seconds, as input\.

[**Distance**](#sensor_Distance) : Measure distance\. Takes the period of measurements, in seconds, as input\.

[**TriggeredPressure**](#sensor_TriggeredPressure) : Measure atmospheric pressure

[**RFIDReader**](#sensor_RFIDReader) : RFIDReader \- read MIFare Classic/ultralight when present\.

[**Accelerometer**](#sensor_Accelerometer) : Measure the acceleration\. Takes the period of measurements, in microseconds, as input\.

[**HallEffect**](#sensor_HallEffect) : React to presence of magnetic field\.

[**TriggeredSoilMoisture**](#sensor_TriggeredSoilMoisture) : Measure the moisture level in the soil\.

[**TriggeredDistance**](#sensor_TriggeredDistance) : Measure distance\.

[\[Top\]](#Calvin)
***
## Module: std <a name="std"></a>

This module organizes actors related to standard operations and is expected to be available anywhere\.

### Actors:

[**Iterate**](#std_Iterate) : Produce sequence of items by iterating over 'token',

[**Sequencer**](#std_Sequencer) : Interleave incoming tokens with end of string token \(EOS\) on outport\.

[**Watchdog**](#std_Watchdog) : Data on inport is passed on to outport unchanged\. If nothing has arrived on the inport after `timeout` seconds, then true is sent on the timeout port\.

[**ClassicDelay**](#std_ClassicDelay) : After first token, pass on token once every 'delay' seconds\.

[**CountTimer**](#std_CountTimer) : Produce a counter token on the output every period seconds

[**Stringify**](#std_Stringify) : Consume a token and stringify its value

[**RecTimer**](#std_RecTimer) : After first token, pass on token once every 'delay' seconds\. \*Deprecated\*

[**Burn**](#std_Burn) : forward a token unchanged and Burns cycles

[**Constant**](#std_Constant) : Send predetermined data on output\. Never ending sequence\.

[**Sum**](#std_Sum) : Read a number and compute a cumulative sum

[**Identity**](#std_Identity) : forward a token unchanged

[**Compare**](#std_Compare) : Perform a REL b where REL is a comparison relation passed as \(a string\) argument\.

[**SampleHold**](#std_SampleHold) : Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value\.

[**Counter**](#std_Counter) : Produce next integer in a sequence 1,2,3,\.\.\.

[**DelayToken**](#std_DelayToken) : Sends input on after a given delay has passed\. Preserves time between tokens\.

[**ConstSequencer**](#std_ConstSequencer) : Consume a token and produce a constant from a sequence

[**Constantify**](#std_Constantify) : Consume a token and produce a constant

[**Trigger**](#std_Trigger) : Pass on given \_data\_ every \_tick\_ seconds

[\[Top\]](#Calvin)
***
## Module: test <a name="test"></a>

This module organizes actors related to testing of Calvin and is only expected to be available during test\.

### Actors:

[**FiniteCounter**](#test_FiniteCounter) : Produce next token in a sequence start, start\+1, \.\.\., start\+steps\-1, EOSToken

[**RandomDelay**](#test_RandomDelay) : Sends input on after a random delay has passed\.

[**Sink**](#test_Sink) : Write tokens to standard output

[**ReplicaIdentity**](#test_ReplicaIdentity) : forward a token with replica index prepended

[**TestProcess**](#test_TestProcess) : This is only intended to be used for testing\.

[**FakeShadow**](#test_FakeShadow) : forward a token unchanged like identity

[\[Top\]](#Calvin)
***
## Module: text <a name="text"></a>

This module organizes actors related to text processing\.

### Actors:

[**PrefixString**](#text_PrefixString) : Prepends \<prefix\> to input tokens and passes them to ouput port as strings

[**LineJoin**](#text_LineJoin) : Join strings into a text token using delimiter 'delim' \(defaults to '\\n'\)

[**Length**](#text_Length) : Return length of string

[**WordCount**](#text_WordCount) : Count occurances of words in a stream of words\.

[**PostfixString**](#text_PostfixString) : Appends \<postfix\> to input tokens and passes them to ouput port as strings

[**Format**](#text_Format) : Format output according to 'fmt' using dict

[**Split**](#text_Split) : Split string into list of strings on delimiter 'delim'\. Consumes delimiter\.

[**Mustache**](#text_Mustache) : Formats string based on template and incoming dictionary

[**RegexMatch**](#text_RegexMatch) : Apply the regex supplied as argument to the incoming text\.

[\[Top\]](#Calvin)
***
## Module: time <a name="time"></a>

Actors related to timing\.

### Actors:

[**Timestamp**](#time_Timestamp) : Return the \(UTC\) time in seconds since Jan 1st 1970

[**Datetime**](#time_Datetime) : Return a dictionary with current date and time\.

[\[Top\]](#Calvin)
***
## Module: web <a name="web"></a>

This module provides actors related to web services\.

### Actors:

[**LocalWeather**](#web_LocalWeather) : Get current weather where runtime is located \(or think it is located\)

[**TriggeredWeather**](#web_TriggeredWeather) : Get current weather at selected destination, given as "city,country code", "city", or ",country code"

[**Twitter**](#web_Twitter) : Post incoming tokens \(text\) as twitter status

[**Pushbullet**](#web_Pushbullet) : Post incoming tokens \(text\) to runtime specific pushbullet channel with given title

[**LocationWeather**](#web_LocationWeather) : Get current weather at selected destination, given as "city,country code", "city", or ",country code"

[\[Top\]](#Calvin)
***
## Actor: context\.PublicAttribute(attribute) <a name="context_PublicAttribute"></a>

Fetch given public attribute of runtime given as a section\.subsection\.subsubsection

### Inports:

**trigger** : Any token will trigger a read 

### Outports:

**value** : The given attribute of this runtime, or null 

### Requires:

sys\.attribute\.public

[\[Top\]](#Calvin) [\[Module: context\]](#context)
***
## Actor: context\.RuntimeName() <a name="context_RuntimeName"></a>

Get name of current runtime

### Inports:

**trigger** : Any token will trigger a read 

### Outports:

**value** : A string denoting the name of this runtime, or null 

### Requires:

sys\.attribute\.indexed

[\[Top\]](#Calvin) [\[Module: context\]](#context)
***
## Actor: context\.RegistryAttribute(attribute) <a name="context_RegistryAttribute"></a>

Fetch given registry attribute of runtime given as a section\.subsection\.subsubsection\. Will only work for locally known attributes\.

### Inports:

**trigger** : Any token will trigger a read 

### Outports:

**value** : The given attribute of this runtime, or null 

### Requires:

sys\.attribute\.indexed

[\[Top\]](#Calvin) [\[Module: context\]](#context)
***
## Actor: data\.Sink() <a name="data_Sink"></a>

Data sink \- usually some form of permanent storage

### Inports:

**data** : a list of json structures to be saved 

### Requires:

data\.sink

[\[Top\]](#Calvin) [\[Module: data\]](#data)
***
## Actor: data\.Source(tags=null) <a name="data_Source"></a>

Data source\.
\{
    "id": "ns=2;s=/Channel/Parameter/rpa[u1,115]",
    "tag": "R115",
    "type": "Double",
    "value": 0.0,
    "serverts": "2017-03-20 15:42:41.600000",
    "sourcets": "2017-03-20 15:42:41.542000",
    "calvints": 1490021096110,
    "status": 0
    "info": "description given for parameter"
\}

### Outports:

**parameter** : description of parameter as shown above 

### Requires:

data\.source

[\[Top\]](#Calvin) [\[Module: data\]](#data)
***
## Actor: data\.PersistentBuffer(buffer\_id, chunk\_size, interval) <a name="data_PersistentBuffer"></a>

Buffer data to file \(when necessary\.\)

### Inports:

**item** : data to be buffered 

### Outports:

**current** : list of data, current and on\-line 

**buffered** : catching up of buffered data, list 

### Requires:

buffer\.persistent, json, sys\.timer\.once

[\[Top\]](#Calvin) [\[Module: data\]](#data)
***
## Actor: exception\.IsEOS() <a name="exception_IsEOS"></a>

Return 'true' if token is EOS\-token

### Inports:

**token** : any token 

### Outports:

**status** : 'true' if input token is EOS\-token, false otherwise 

[\[Top\]](#Calvin) [\[Module: exception\]](#exception)
***
## Actor: exception\.ExceptionHandler(replacement=null, replace=false) <a name="exception_ExceptionHandler"></a>

Scan tokens for Exceptions\.

Any non\-exception or EOS is simply passed on\. Exceptions other than EOS are replaced
with an EOS token on the ouput 'token' port unless optional 'replace' argument is true,
in which case 'replacement' argument \(defaults to null\) is produced\.
Any exception \(including EOS\) are produces its reason on the 'status' output port\.

### Inports:

**token** : any token 

### Outports:

**token** : input token or EOS/replacement on exception 

**status** : reason for any exception tokens encountered \(including EOS\) 

[\[Top\]](#Calvin) [\[Module: exception\]](#exception)
***
## Actor: flow\.Alternate2() <a name="flow_Alternate2"></a>

Alternating between two streams of tokens

### Inports:

**token\_1** : first token stream 

**token\_2** : second token stream 

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Collect() <a name="flow_Collect"></a>

Collect tokens from many ports on the inport

### Inports:

**token** : collecting token stream _Properties(routing:collect\-unordered)_

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.CollectCompleteDict(mapping) <a name="flow_CollectCompleteDict"></a>

Collect tokens from token port, forming a dict according to mapping\. Will only produce
a complete dictionary\.

### Inports:

**token** : token _Properties(routing:collect\-all\-tagged)_

### Outports:

**dict** : Collected dictionary according to 'mapping' 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.DispatchDict(mapping) <a name="flow_DispatchDict"></a>

Route tokens to the ports connected to the fan\-out port token according to 'mapping'

For unrecognized mappings tokens are routed to 'default' port\.

### Inports:

**dict** : dictionary 

### Outports:

**token** : Dispatching tokens to connected ports according to 'mapping' _Properties(routing:dispatch\-mapped)_

**default** : Default route for unknown token values 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Alternate(order) <a name="flow_Alternate"></a>

Fetch tokens from the fan\-in port in the order given by the argument 'order'

### Inports:

**token** : incoming tokens from connected ports in order _Properties(routing:collect\-all\-tagged)_

### Outports:

**token** : tokens collected from ports as given by order 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Terminator() <a name="flow_Terminator"></a>

Acts like a true sink\.

This behaviour is useful if an actor produces outputs that will never be used
in a particular application\. Because of how the runtime works, all output
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.

### Inports:

**void** : A port that will consume tokens 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Dispatch() <a name="flow_Dispatch"></a>

Dispatch tokens to all connected outports, aiming at keeping all queues equal, i\.e\. the token will end up in the smallest queue at all times\.

### Inports:

**token** : incoming token stream 

### Outports:

**token** : outgoing token stream _Properties(routing:round\-robin)_

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Bool() <a name="flow_Bool"></a>

Any token on the inport will be tested for truth value\.
The following values are considered false:

null
false
zero of any numeric type, for example, 0, 0L, 0\.0, 0j
any empty sequence, for example, "", \(\), \[\]
any empty mapping, for example, \{\}

All other values are considered true

### Inports:

**token** : a token to evaluate to either true or false 

### Outports:

**bool** : true or false 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Void() <a name="flow_Void"></a>

Acts like a source but will never generate tokens\.

This behaviour is useful if an actor has inputs that will never be used
in a particular application\. Because of how the runtime works, all input
ports must be connected before the application can run, so leaving a port
unconnected is not an option\.

### Outports:

**void** : A port that will never produce tokens 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.CollectDict(mapping) <a name="flow_CollectDict"></a>

Collect tokens from token port, forming a dict according to mapping\. May produce
a partial dictionary\.

### Inports:

**token** : token _Properties(routing:collect\-any\-tagged)_

### Outports:

**dict** : Collected dictionary according to 'mapping' 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Join() <a name="flow_Join"></a>

Join two streams of tokens\. Deprecated\.

Note: This actor gives preference to token\_1, hence if there is
always a token available on that port, then token\_2 will starve\.
The actor you are looking for is probably flow\.Collect or possibly
flow\.Alternate2

### Inports:

**token\_1** : first token stream 

**token\_2** : second token stream 

### Outports:

**token** : resulting token stream 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Switch() <a name="flow_Switch"></a>

Switch data paths depending on 'switch'

Switch assumes 'false' or 'true' as input to 'switch', other values are considered 'false'\.

### Inports:

**switch** : Switch data paths a\-\>b, b\-\>a if 'true, else a\-\>a, b\-\>b 

**a** : token 

**b** : token 

### Outports:

**a** : token 

**b** : token 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Deselect() <a name="flow_Deselect"></a>

Route token from 'case\_true' or 'case\_false' to 'data' port depending on 'select'

Deselect assumes 'false' or 'true' as input, values outside that
range will default to 'case\_false'\.

### Inports:

**case\_false** : Token to output 'data' if select token is 'false' 

**case\_true** : Token to output 'data' if select token is 'true' 

**select** : Select which inport will propagate to 'data' port 

### Outports:

**data** : Token from 'case\_true' or 'case\_false' port 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Dealternate2() <a name="flow_Dealternate2"></a>

Split token stream into two streams of tokens \(odd and even tokens\)

### Inports:

**token** : incoming token stream 

### Outports:

**token\_1** : first token stream 

**token\_2** : second token stream 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Select() <a name="flow_Select"></a>

Route 'data' token to 'case\_true' or 'case\_false' port depending on 'select'

Select assumes false or true as input, values outside that
range will default to 'case\_false'\.

### Inports:

**select** : Select output for token on 'data' port 

**data** : Token to send to 'case\_true' or 'case\_false' port 

### Outports:

**case\_false** : Token from input 'data' if select token is false 

**case\_true** : Token from input 'data' if select token is true 

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Init(data) <a name="flow_Init"></a>

Insert an initial token \(data\) before passing all others through

### Inports:

**in** : Any token 

### Outports:

**out** : Data given as parameter followed by data from in port 

### Requires:

sys\.schedule

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: flow\.Dealternate(order) <a name="flow_Dealternate"></a>

Route tokens to the ports connected to the fan\-out port token in the order given by the argument 'order'

### Inports:

**token** : Any token 

### Outports:

**token** : Dispatching tokens to connected ports in order _Properties(routing:dispatch\-ordered)_

[\[Top\]](#Calvin) [\[Module: flow\]](#flow)
***
## Actor: io\.DigitalIn() <a name="io_DigitalIn"></a>

Edge triggered digital input in runtime\-defined pin\.

### Outports:

**state** : 1/0 when edge goes high/low 

### Requires:

io\.digitalin

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.PWM() <a name="io_PWM"></a>

Pulse width modulation on runtime\-defined pin\.

### Inports:

**dutycycle** : new dutycycle 

### Requires:

io\.pwm

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Light() <a name="io_Light"></a>

Set state of a light \(e\.g\. an LED or a lightbulb\)

### Inports:

**on** : true if light should be on, false if turned off 

### Requires:

io\.light

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Log(loglevel) <a name="io_Log"></a>

Write data to calvin log using specified loglevel\.
Supported loglevels: INFO, WARNING, ERROR

### Inports:

**data** : data to be logger 

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.StandardIn() <a name="io_StandardIn"></a>

Reads from Standard IN, and send each read line as a token on output port

### Outports:

**out** : Each token is a line of text, or EOSToken\. 

### Requires:

io\.stdin

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.TiltSwitch() <a name="io_TiltSwitch"></a>

React to changes in a TiltSwitch\.

### Outports:

**open** : state true=closed, false=open 

### Requires:

io\.tiltswitch

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Buzzer() <a name="io_Buzzer"></a>

Buzz

### Inports:

**on** : true/false for on/off 

### Requires:

io\.buzzer

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Switch() <a name="io_Switch"></a>

Creates a on/off switch\.

### Outports:

**state** : 0/1 according to switch state 

### Requires:

io\.switch

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Button(text="Button") <a name="io_Button"></a>

Handle a button and trigger on state changes\.

### Outports:

**state** : Button state 1=pressed, 0=not pressed 

### Requires:

io\.button

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Print() <a name="io_Print"></a>

Print data to standard out of runtime\. Note that what constitutes standard out varies\.

### Inports:

**token** : data to write 

### Requires:

io\.stdout

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.DigitalOut() <a name="io_DigitalOut"></a>

Set runtime defined\-pin to inport state\.

### Inports:

**state** : 1/0 

### Requires:

io\.digitalout

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.Knob() <a name="io_Knob"></a>

Read a knob to see which way it turned\.

### Outports:

**direction** : clockwise or anti\-clockwise 

### Requires:

io\.knob

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.ServoMotor() <a name="io_ServoMotor"></a>

Rotate servo given degrees\.

### Inports:

**angle** : set servo to given angle 

### Requires:

io\.servomotor

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.LogError() <a name="io_LogError"></a>

Write data to system log at loglevel "Error"

### Inports:

**data** : data to be logged 

### Requires:

log\.error

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.FileReader() <a name="io_FileReader"></a>

Read a file line by line, and send each line as a token on output port

### Inports:

**filename** : File to read\. If file doesn't exist, an ExceptionToken is produced 

### Outports:

**out** : Each token is a line of text, or EOSToken\. 

### Requires:

io\.filereader, io\.filesize

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.LogInfo() <a name="io_LogInfo"></a>

Write data to system log at loglevel "INFO"

### Inports:

**data** : data to be logged 

### Requires:

log\.info

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.FileWriter(basename, suffix="") <a name="io_FileWriter"></a>

Writes input 'data' to file 'basename' \+ some counter \+ '\.' \+ suffix
End of stream token changes file

### Inports:

**data** : data 

### Requires:

io\.filewriter

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: io\.LogWarning() <a name="io_LogWarning"></a>

Write data to system log at loglevel "warning"

### Inports:

**data** : data to be logged 

### Requires:

log\.warning

[\[Top\]](#Calvin) [\[Module: io\]](#io)
***
## Actor: json\.SetValues() <a name="json_SetValues"></a>

Modify a container \(list or dictionary\)

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 

**keys** : A list of indices \(integer\), keys \(string\), or a \(possibly mixed\) list for nested containers 

**values** : A list of values to set for the corresponding keys 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.List(pre\_list=null, post\_list=null, n=1) <a name="json_List"></a>

Create a list\.

Consumes 'n' tokens  to produce a list, 'n' defaults to 1\. If 'n' is zero or negative,
consumes tokens until EOS encountered \(variable list length\)\.
The optional arguments pre\_list and post\_list are used to prepend and extend the list before
delivering the final list\.
Will produce an ExceptionToken if EOS is encountered when n \> 0, or if an ExceptionToken is
encountered regardless of value of 'n'\.

### Inports:

**item** : items to append to list 

### Outports:

**list** : a list of consumed items 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.SetDefaults() <a name="json_SetDefaults"></a>

Modify a dictionary part of container if key does not exist \(key must be string\)

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 

**keys** : A list of keys \(string\), or a \(possibly mixed\) list for nested containers \(must point to dictionary key\) 

**values** : A list of default values to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.SetDefault() <a name="json_SetDefault"></a>

Modify a dictionary part of container if key does not exist \(key must be string\)

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 

**key** : key \(string\), or a \(possibly mixed\) list for nested containers 

**value** : default value to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.GetValues() <a name="json_GetValues"></a>

Extract values from a container using list of keys/indices

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range, or key is not present in dictionary\.

### Inports:

**container** : a dictionary, list or a nested mix of them 

**keys** : A list of items to access using index \(integer\), key \(string\), or a \(possibly mixed\) list for nested containers 

### Outports:

**values** : A list of values for the specifiers in keys 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.ToString(exception\_output=null) <a name="json_ToString"></a>

Transform data to JSON\-string

Exception tokens will produce "null" as output unless another value is supplied
through the optional 'exception\_output' argument\.

### Inports:

**data** : any kind of token 

### Outports:

**string** : JSON\-formatted string 

### Requires:

json

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.GetValue() <a name="json_GetValue"></a>

Extract a value from a container using key/index

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range, or key is not present in dictionary\.

### Inports:

**container** : a dictionary, list or a nested mix of them 

**key** : index \(integer\), key \(string\), or a \(possibly mixed\) list for nested containers 

### Outports:

**value** : value for the key/index/list 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.Dict(n=1) <a name="json_Dict"></a>

Create a dict

Consume 'n' key/value pairs to produce a dictionary, 'n' defaults to 1\.
If 'n' is zero or negative, consume key/value pairs until EOS encountered
on both input ports\. If EOS is only encountered on one port, produce an execption\.

### Inports:

**key** : key must be string 

**value** : can be any token 

### Outports:

**dict** : dictionary or Exception 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.FromString(exception\_output=null) <a name="json_FromString"></a>

Transform JSON\-formatted string to value

Invalid input will produce an Exception token as output unless another value is supplied
through the optional 'exception\_output' argument\.
N\.B\. Using 'null' for 'exception\_output' will produce an ExceptionToken rather than 'null'\.

### Inports:

**string** : JSON\-formatted string 

### Outports:

**data** : data read from input string 

### Requires:

json

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.SetValue() <a name="json_SetValue"></a>

Modify a container \(list or dictionary\)

If container is a list then the key must be an integer index \(zero\-based\), or a list of indices if for nested lists\.
If container is a dictionary the key must be a string or list of \(string\) keys for nested dictionaries\.
It is OK to make a key list of mixed strings and integers if the container comprises nested dictionaries and lists\.
Produce an ExceptionToken if mapping between key and \(sub\-\)container is incorrect, or if a  integer index is out of range\.
N\.B\. This actor will incur a performance penalty from a deep copy operation\. Use wisely\.

### Inports:

**container** : a list or dictionary 

**key** : index \(integer\), key \(string\), or a \(possibly mixed\) list for nested containers 

**value** : value to set 

### Outports:

**container** : a modified container 

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: json\.Items() <a name="json_Items"></a>

Produce all items from a list as a sequence of tokens\.

Produce an exception token if data is not a list\.

### Inports:

**list** : a list 

### Outports:

**item** : items of list in order 

### Requires:

copy

[\[Top\]](#Calvin) [\[Module: json\]](#json)
***
## Actor: kappa\.Sink(buffer\_size=5) <a name="kappa_Sink"></a>

Sink for kappa results\. Parameter buffer\_size determines maximum number of items to hold

### Inports:

**in** : Any token 

### Requires:

kappa

[\[Top\]](#Calvin) [\[Module: kappa\]](#kappa)
***
## Actor: kappa\.Source() <a name="kappa_Source"></a>

Load up tokens for a kappa

### Outports:

**out** : Any token 

### Requires:

kappa

[\[Top\]](#Calvin) [\[Module: kappa\]](#kappa)
***
## Actor: math\.RandomInteger(lower, upper) <a name="math_RandomInteger"></a>

Produce random integer in range \[lower \.\.\. upper\-1\]

### Inports:

**trigger** : Any token 

### Outports:

**integer** : Random integer in range \[lower \.\.\. upper\-1\] 

### Requires:

math\.random

[\[Top\]](#Calvin) [\[Module: math\]](#math)
***
## Actor: math\.RandomNumber(lower, upper) <a name="math_RandomNumber"></a>

Produce random number \(floating point\) in range \[lower \.\.\. upper\)

### Inports:

**trigger** : Any token 

### Outports:

**number** : Random number in range \[lower \.\.\. upper\) 

### Requires:

math\.random

[\[Top\]](#Calvin) [\[Module: math\]](#math)
***
## Actor: math\.Evaluate(expr) <a name="math_Evaluate"></a>

Evaluate arithmetic expression 'expr' with two arguments, passed as \(a string\) argument\.

### Inports:

**x** : a number 

**y** : a number 

### Outports:

**result** : value expr with x and y substituted for given values 

### Requires:

math\.arithmetic\.eval

[\[Top\]](#Calvin) [\[Module: math\]](#math)
***
## Actor: math\.Compute(op) <a name="math_Compute"></a>

Perform a OP b where OP is the operator passed as \(a string\) argument\.

Allowed values for OP are:
\+, \-, \*, /, div \(integer division\), mod \(modulo\)

### Inports:

**a** : a token 

**b** : a token 

### Outports:

**result** : result of 'a' OP 'b' 

### Requires:

math\.arithmetic\.operator

[\[Top\]](#Calvin) [\[Module: math\]](#math)
***
## Actor: media\.ImageSource() <a name="media_ImageSource"></a>

When token on input, get an image\.

### Inports:

**trigger** : anything 

### Outports:

**b64image** : generated image 

### Requires:

image\.source

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.Bell() <a name="media_Bell"></a>

Triggers a audible or visible bell \(runtime dependent\)\.

### Inports:

**trigger** : any token triggers the bell\. 

### Requires:

notify\.bell

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.FaceCounter() <a name="media_FaceCounter"></a>

Counts faces in a base64 encoded jpg image

### Inports:

**b64image** : Image to analyze 

### Outports:

**objects** : number of faces found in image 

### Requires:

image\.facedetection

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.ObjectCounter() <a name="media_ObjectCounter"></a>

Counts objects in a base64 encoded jpg image

### Inports:

**b64image** : Image to analyze 

### Outports:

**objects** : number of objects found in image 

### Requires:

image\.objectdetection

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.ObjectFinder() <a name="media_ObjectFinder"></a>

Finds and marks objects in a base64 encoded jpg image function

### Inports:

**b64image** : Image to analyze 

### Outports:

**b64image** : New image with all detected objects marked 

### Requires:

image\.objectfinding

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.PlayAudio(audiofile) <a name="media_PlayAudio"></a>

Play audio file  \<audiofile\>\.

### Inports:

**play** : starts playing file when true 

### Requires:

media\.audio

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.ImageSink() <a name="media_ImageSink"></a>

Incoming tokens, as base64 endoded images, sent to renderer\.

### Inports:

**b64image** : base64 encoded jpg 

### Requires:

image\.render

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: media\.FaceFinder() <a name="media_FaceFinder"></a>

Finds and marks faces in a base64 encoded jpg image function

### Inports:

**b64image** : Image to analyze 

### Outports:

**b64image** : New image with all detected faces marked 

### Requires:

image\.facefinding

[\[Top\]](#Calvin) [\[Module: media\]](#media)
***
## Actor: misc\.ExplicitStateExample() <a name="misc_ExplicitStateExample"></a>

Demonstrate \(and test\) explicit state handling in actors\.
In order to migrate this actor, potentially to non\-python platforms,
we need to explicitly handle set/get state for the custom wrap object\.

### Inports:

**token** : any token 

### Outports:

**token** : a string with input token wrapped in '\(\(\(' and '\)\)\)' 

[\[Top\]](#Calvin) [\[Module: misc\]](#misc)
***
## Actor: net\.HTTPPutS(url, headers, params, auth) <a name="net_HTTPPutS"></a>

HTTP method PUT
    url : url to send to
    params : dictionary with query parameters (or null)
    headers: dictionary with headers to include in request (or null)
    auth : dictionary with authtype (basic/digest), username and password (or null)

### Inports:

**data** : execute request, include data as body if not null or boolean 

### Outports:

**status** : status of request 

**headers** : JSON dictionary of incoming headers 

**data** : body of response \(if any\) 

### Requires:

http\.put

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.UDPListener() <a name="net_UDPListener"></a>

Listen for UDP messages on a given port\.

Control port takes control commands of the form \(uri only applicable for connect\.\)

    {
        "command" : "listen"/"stop",
        "uri": "udp://<ipv4 address>:<port>"
    }

### Inports:

**control\_in** : JSON containing host & port to listen to\. 

### Outports:

**data\_out** : Data received on the UDP port will be sent as tokens\. 

### Requires:

network\.udplistener, regexp

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPGet() <a name="net_HTTPGet"></a>

Get contents of URL

### Inports:

**URL** : URL to get 

**params** : dictionary with query parameters \(optional\) 

**headers** : dictionary with headers to include in request \(optional\) 

**auth** : dictionary with authtype \(basic/digest\), username and password \(optional\) 

### Outports:

**status** : HTTP status of request 

**headers** : dictionary of response headers 

**data** : body of response \(only if body is non\-empty\) 

### Requires:

http\.get

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPPost() <a name="net_HTTPPost"></a>

Post data to URL

### Inports:

**URL** : URL to post to 

**data** : Data to post 

**params** : dictionary with query parameters \(optional\) 

**headers** : dictionary with headers to include in request \(optional\) 

**auth** : dictionary with authtype \(basic/digest\), username and password \(optional\) 

### Outports:

**status** : HTTP status of request 

**headers** : dictionary of response headers 

**data** : body of response \(only if body is non\-empty\) 

### Requires:

http\.post

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.SimpleUDPSender(address, port) <a name="net_SimpleUDPSender"></a>

Send all incoming tokens to given address/port over UDP

### Inports:

**data** : Each received token will be sent to address set via control port 

### Requires:

network\.socketclient

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPGetS(url, headers, params, auth) <a name="net_HTTPGetS"></a>

HTTP method GET
    url : url to send to
    params : dictionary with query parameters (or null)
    headers: dictionary with headers to include in request (or null)
    auth : dictionary with authtype (basic/digest), username and password (or null)

### Inports:

**data** : execute request, include data as body if not null or boolean 

### Outports:

**status** : status of request 

**headers** : JSON dictionary of incoming headers 

**data** : body of response \(if any\) 

### Requires:

http\.get

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.UDPSender() <a name="net_UDPSender"></a>

Send all incoming tokens to given address/port over UDP

Control port takes control commands of the form \(uri only applicable for connect\.\)

    {
        "command" : "connect"/"disconnect",
        "uri": "udp://<address>:<port>"
    }

### Inports:

**data\_in** : Each received token will be sent to address set via control port 

**control\_in** : Control port 

### Requires:

network\.socketclient, regexp

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPDeleteS(url, headers, params, auth) <a name="net_HTTPDeleteS"></a>

HTTP method DELETE

url : url to send to
params : dictionary with query parameters \(or null\)
headers: dictionary with headers to include in request \(or null\)
auth : dictionary with authtype \(basic/digest\), username and password \(or null\)

### Inports:

**data** : execute request, include data as body if not null or boolean 

### Outports:

**status** : status of request 

**headers** : JSON dictionary of incoming headers 

**data** : body of response \(if any\) 

### Requires:

http\.delete

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPDelete() <a name="net_HTTPDelete"></a>

Send delete to URL

### Inports:

**URL** : URL to send delete to 

**params** : dictionary with query parameters \(optional\) 

**headers** : dictionary with headers to include in request \(optional\) 

**auth** : dictionary with authtype \(basic/digest\), username and password \(optional\) 

### Outports:

**status** : HTTP status of request 

**headers** : dictionary of response headers 

**data** : body of response \(only if body is non\-empty\) 

### Requires:

http\.delete

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.SimpleUDPListener(address) <a name="net_SimpleUDPListener"></a>

Listen for UDP messages on a given port\. Address is of the form "ip:port" \(note: ip is ipv4\)

### Outports:

**data** : data in packets received on the UDP port will forwarded as tokens\. 

### Requires:

network\.udplistener

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.BasicAuthHeader() <a name="net_BasicAuthHeader"></a>

Generate Basic Authorization header from username/password

### Inports:

**credential** : JSon with values for "username" and "password" 

### Outports:

**header** : Authorization header 

### Requires:

base64

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.TCPServer(delimiter="\\r\\n", max\_length=8192, mode="line") <a name="net_TCPServer"></a>

Etablish a TCP connection and forward all tokens except EOST on this connection\.
Any recevied data on the TCP connection is forwarded according to either Line mode or Raw mode\.

### Inports:

**host** : The host name as a string 

**port** : The port number 

**handle** : A handle to the connection for which the data is meant\. 

**token** : Each received token will be sent to the client matching the handle\. 

### Outports:

**handle** : A handle to the connection from which the data was received\. 

**token** : Data received on the TCP connection will be sent as tokens\. 

### Requires:

network\.tcpserver

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.MQTTSubscriber(hostname, port, topics, settings) <a name="net_MQTTSubscriber"></a>

Subscribe to given topics \(list of mqtt \), output messages on message\-port

Arguments:
  hostname: \<ip/name of mqtt broker\>,
  port: \<port to use on mqtt broker\>,
  topics: \<list of topics to subscribe to\>

settings is a dictionary with optional arguments :
    {
      "tls": {
          "ca_certs": <ca certs>, "certfile": <certfile>, "keyfile": <keyfile>,
          "tls_version": <tls version>, "ciphers": <ciphers>
      },
      "auth": { "username": <username "password": <password> },
      "will": { "topic": <topic>, "payload": <payload> },
      "transport": <tcp or websocket>,
      "client_id": <id of this mqtt client>
    }

### Outports:

**message** : dictionary \{"topic": \<topic\>, "payload": \<payload\>\} 

### Requires:

mqtt\.subscribe

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.MQTTPublisher(hostname, port, settings) <a name="net_MQTTPublisher"></a>

Publish all incoming messages to given broker"

Arguments:
  hostname: \<ip/name of of mqtt broker\>,
  port: \<port to use on mqtt broker\>,

Settings is a dictionary with optional arguments\.

    {
      "tls": {
          "ca_certs": <ca certs>, "certfile": <certfile>, "keyfile": <keyfile>,
          "tls_version": <tls version>, "ciphers": <ciphers>
      },
      "auth": { "username": <username "password": <password> },
      "will": { "topic": <topic>, "payload": <payload> },
      "transport": <tcp or websocket>,
      "client_id": <id of this mqtt client>
      "topic": <prefix all outgoing message topics with this>
    }

### Inports:

**topic** : topic of message 

**payload** : payload of message 

### Requires:

mqtt\.publish

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPPostS(url, headers, params, auth) <a name="net_HTTPPostS"></a>

HTTP method POST
    url : url to send to
    params : dictionary with query parameters (or null)
    headers: dictionary with headers to include in request (or null)
    auth : dictionary with authtype (basic/digest), username and password (or null)

### Inports:

**data** : execute request, include data as body if not null or boolean 

### Outports:

**status** : status of request 

**headers** : JSON dictionary of incoming headers 

**data** : body of response \(if any\) 

### Requires:

http\.post

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.HTTPPut() <a name="net_HTTPPut"></a>

Post data to URL

### Inports:

**URL** : URL to put to 

**data** : Data to put 

**params** : dictionary with query parameters \(optional\) 

**headers** : dictionary with headers to include in request \(optional\) 

**auth** : dictionary with authtype \(basic/digest\), username and password \(optional\) 

### Outports:

**status** : HTTP status of request 

**headers** : dictionary of response headers 

**data** : body of response \(only if body is non\-empty\) 

### Requires:

http\.put

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: net\.TCPClient(delimiter="\\r\\n", mode="delimiter") <a name="net_TCPClient"></a>

Etablish a TCP connection and forward all tokens\.
Any recevied data on the TCP connection is forwarded according to protocol\.

### Inports:

**data\_in** : Each received token will be sent out through the TCP connection\. 

**control\_in** : Each received token will be sent out through the TCP connection\. 

### Outports:

**data\_out** : Data received on the TCP connection will be sent as tokens\. 

### Requires:

network\.socketclient, regexp

[\[Top\]](#Calvin) [\[Module: net\]](#net)
***
## Actor: sensor\.TriggeredTemperature() <a name="sensor_TriggeredTemperature"></a>

Measure temperature\.

### Inports:

**trigger** : any token triggers meausurement 

### Outports:

**centigrade** : temperature, in centigrade 

### Requires:

io\.temperature

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.LightBreaker() <a name="sensor_LightBreaker"></a>

React to changes in a sensor\.

### Outports:

**open** : state true=closed, false=open 

### Requires:

io\.lightbreaker

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.TriggeredRelativeHumidity() <a name="sensor_TriggeredRelativeHumidity"></a>

Read Relative Humidity when told to\.

### Inports:

**measure** : Triggers a temperature reading 

### Outports:

**percent** : The measured humidity in percent 

### Requires:

io\.humidity

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.Gyroscope(period) <a name="sensor_Gyroscope"></a>

Measure the rotation\. Takes the period of measurements, in microseconds, as input\.

### Outports:

**rotation** : Rotation around the x,y and z axis\. Is returned as a dict with the x,y, and z keys\. 

### Requires:

io\.gyroscope

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.Temperature(period) <a name="sensor_Temperature"></a>

Measure temperature\. Takes the period of measurements, in seconds, as input\.

### Outports:

**centigrade** : temperature, in centigrade 

### Requires:

io\.temperature, sys\.timer\.once

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.Distance(period) <a name="sensor_Distance"></a>

Measure distance\. Takes the period of measurements, in seconds, as input\.

### Outports:

**meters** : distance, in meters 

### Requires:

io\.distance, sys\.timer\.repeating

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.TriggeredPressure() <a name="sensor_TriggeredPressure"></a>

Measure atmospheric pressure

### Inports:

**trigger** : any token triggers measurement 

### Outports:

**mbar** : atmospheric pressure, in millibars 

### Requires:

io\.pressure

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.RFIDReader() <a name="sensor_RFIDReader"></a>

RFIDReader \- read MIFare Classic/ultralight when present\.

### Outports:

**data** : \{"cardno": uid, "data": \<data\>, "timestamp": \<timestamp\>\} 

### Requires:

io\.rfid, time

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.Accelerometer(period) <a name="sensor_Accelerometer"></a>

Measure the acceleration\. Takes the period of measurements, in microseconds, as input\.

### Outports:

**acceleration** : Acceleration as a dict with the x,y, and z directions\. 

### Requires:

io\.accelerometer

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.HallEffect() <a name="sensor_HallEffect"></a>

React to presence of magnetic field\.

### Outports:

**state** : true if magnetic field present, false otherwise 

### Requires:

io\.hallswitch

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.TriggeredSoilMoisture() <a name="sensor_TriggeredSoilMoisture"></a>

Measure the moisture level in the soil\.

### Inports:

**trigger** : any token triggers meausurement 

### Outports:

**level** : moisture level, in percent 

### Requires:

io\.soilmoisture

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: sensor\.TriggeredDistance() <a name="sensor_TriggeredDistance"></a>

Measure distance\.

### Inports:

**trigger** : any token triggers meausurement 

### Outports:

**meters** : distance, in meters 

### Requires:

io\.distance

[\[Top\]](#Calvin) [\[Module: sensor\]](#sensor)
***
## Actor: std\.Iterate() <a name="std_Iterate"></a>

Produce sequence of items by iterating over 'token',
or simply pass 'token' along if not iterable \(i\.e\. list, dict, or string\)

N\.B\. Empty iterables produces a 'null' token\.

FIXME: Is 'null' production the right thing? Exception? Nothing?

### Inports:

**token** : any token 

### Outports:

**item** : item \(or value if input is dictionary\) 

**index** : index of item \(or key if input is dictionary\) 

### Requires:

copy

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Sequencer() <a name="std_Sequencer"></a>

Interleave incoming tokens with end of string token \(EOS\) on outport\.

### Inports:

**data\_in** : Tokens, any kind\. 

### Outports:

**data\_out** : Tokens seen on input, interleaved with EOS 

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Watchdog(timeout, immediate) <a name="std_Watchdog"></a>

Data on inport is passed on to outport unchanged\. If nothing has arrived on the inport after `timeout` seconds, then true is sent on the timeout port\.
If parameter `immediate` is false, then the timer will not start until at least one token has arrived, otherwise it will start upon instantiation\.

### Inports:

**data** : anything 

### Outports:

**data** : whatever arrived on the inport of the same name 

**timeout** : true iff timeout seconds has passed without tokens on inport 

### Requires:

sys\.timer\.once

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.ClassicDelay(delay) <a name="std_ClassicDelay"></a>

After first token, pass on token once every 'delay' seconds\.

### Inports:

**token** : anything 

### Outports:

**token** : anything 

### Requires:

sys\.timer\.repeating

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.CountTimer(start=1, sleep=0\.1, steps=9223372036854775807) <a name="std_CountTimer"></a>

Produce a counter token on the output every period seconds
and for steps times, using a timer\.

### Outports:

**integer** : Integer counter 

### Requires:

sys\.timer\.once, sys\.timer\.repeating

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Stringify(encoding=null) <a name="std_Stringify"></a>

Consume a token and stringify its value

### Inports:

**in** :  

### Outports:

**out** :  

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.RecTimer(delay) <a name="std_RecTimer"></a>

After first token, pass on token once every 'delay' seconds\. \*Deprecated\*

This actor is identical to ClassicDelay\.

### Inports:

**token** : anything 

### Outports:

**token** : anything 

### Requires:

sys\.timer\.repeating

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Burn(duration=0\.1, dump=false) <a name="std_Burn"></a>

forward a token unchanged and Burns cycles

### Inports:

**token** : a token 

### Outports:

**token** : the same token 

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Constant(data) <a name="std_Constant"></a>

Send predetermined data on output\. Never ending sequence\.

### Outports:

**token** : given data 

### Requires:

sys\.schedule

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Sum() <a name="std_Sum"></a>

Read a number and compute a cumulative sum

### Inports:

**integer** : Number 

### Outports:

**integer** : Cumulative sum 

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Identity(dump=false) <a name="std_Identity"></a>

forward a token unchanged

### Inports:

**token** : a token 

### Outports:

**token** : the same token 

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Compare(rel) <a name="std_Compare"></a>

Perform a REL b where REL is a comparison relation passed as \(a string\) argument\.

Allowed values for REL are:
=, \<, \>, \<=, \>=, \!=

### Inports:

**a** : a token 

**b** : a token 

### Outports:

**result** : true or false according to result of 'a' REL 'b' 

### Requires:

math\.arithmetic\.eval

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.SampleHold(default=null) <a name="std_SampleHold"></a>

Sample 'in' and hold it internally if 'sample' input is true, replacing any previous value\.

Produce the held token on the 'out' port regardless of wether 'sample' is true or false\.
Assumes 'false' or 'true' as input to 'sample', other values are considered 'false'\.

### Inports:

**sample** : Sample 'in' if true\. 

**in** : A token 

### Outports:

**out** : The currently held token, or the 'default' argument if not sampled yet\. 

### Requires:

copy

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Counter() <a name="std_Counter"></a>

Produce next integer in a sequence 1,2,3,\.\.\.

### Outports:

**integer** : Integer 

### Requires:

sys\.schedule

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.DelayToken(delay) <a name="std_DelayToken"></a>

Sends input on after a given delay has passed\. Preserves time between tokens\.

### Inports:

**token** : anything 

### Outports:

**token** : anything 

### Requires:

sys\.timer\.once

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.ConstSequencer(sequence) <a name="std_ConstSequencer"></a>

Consume a token and produce a constant from a sequence

### Inports:

**in** :  

### Outports:

**out** :  

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Constantify(constant) <a name="std_Constantify"></a>

Consume a token and produce a constant

### Inports:

**in** :  

### Outports:

**out** :  

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: std\.Trigger(tick, data) <a name="std_Trigger"></a>

Pass on given \_data\_ every \_tick\_ seconds

### Outports:

**data** : given data 

### Requires:

sys\.timer\.repeating

[\[Top\]](#Calvin) [\[Module: std\]](#std)
***
## Actor: test\.FiniteCounter(start=0, replicate\_mult=false, repeat=false, steps=9223372036854775807, stopped=false) <a name="test_FiniteCounter"></a>

Produce next token in a sequence start, start\+1, \.\.\., start\+steps\-1, EOSToken
If repeat is True will repeat sequence

### Outports:

**integer** : Integer 

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: test\.RandomDelay() <a name="test_RandomDelay"></a>

Sends input on after a random delay has passed\.

### Inports:

**token** : anything 

### Outports:

**token** : anything 

### Requires:

math\.random, sys\.timer\.once

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: test\.Sink(store\_tokens=false, active=true, quiet=false) <a name="test_Sink"></a>

Write tokens to standard output

### Inports:

**token** : Any token 

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: test\.ReplicaIdentity(dump=false) <a name="test_ReplicaIdentity"></a>

forward a token with replica index prepended

### Inports:

**token** : a token 

### Outports:

**token** : the prepended token 

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: test\.TestProcess(eval\_str, replicate\_str=null, dump=false, kwargs=null) <a name="test_TestProcess"></a>

This is only intended to be used for testing\.
Perform processing on input token and send out\.

### Inports:

**data** : a token 

### Outports:

**result** : result of processing 

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: test\.FakeShadow(dump=false) <a name="test_FakeShadow"></a>

forward a token unchanged like identity
Starts as shadow and can be later changed to not be a shadow
by having a fakeshadow requires \(but needs to be migrated to reeval\)

### Inports:

**token** : a token 

### Outports:

**token** : the same token 

### Requires:

mock\.shadow

[\[Top\]](#Calvin) [\[Module: test\]](#test)
***
## Actor: text\.PrefixString(prefix="\-") <a name="text_PrefixString"></a>

Prepends \<prefix\> to input tokens and passes them to ouput port as strings

### Inports:

**in** : Text token 

### Outports:

**out** : Prefixed text token 

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.LineJoin(delim="\\n") <a name="text_LineJoin"></a>

Join strings into a text token using delimiter 'delim' \(defaults to '\\n'\)

Consume consecutive strings until an end\-of\-stream \(EOSToken\) is received,
which triggers an output of the joined lines\. After receiving the EOFToken,
the LineJoin is reset and ready for new lines to join\.

### Inports:

**line** : arbitrary string 

### Outports:

**text** : strings joined by 

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.Length() <a name="text_Length"></a>

Return length of string

### Inports:

**string** : arbitrary string 

### Outports:

**length** :  

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.WordCount() <a name="text_WordCount"></a>

Count occurances of words in a stream of words\.

### Inports:

**in** : a word 

### Outports:

**out** : count for each word 

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.PostfixString(postfix="\-") <a name="text_PostfixString"></a>

Appends \<postfix\> to input tokens and passes them to ouput port as strings

### Inports:

**in** : Text token 

### Outports:

**out** : Postfixed text token 

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.Format(fmt) <a name="text_Format"></a>

Format output according to 'fmt' using dict

Format string uses "\{access\.key\.path\}" to access dict

### Inports:

**dict** :  

### Outports:

**text** : Formatted string 

### Requires:

regexp

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.Split(delim) <a name="text_Split"></a>

Split string into list of strings on delimiter 'delim'\. Consumes delimiter\.

### Inports:

**text** : arbitrary string 

### Outports:

**lines** : list of strings 

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.Mustache(fmt) <a name="text_Mustache"></a>

Formats string based on template and incoming dictionary

Format string uses "\{\{access\.key\.path\}\}" to access dict
Also refer to Mustache documentation \(http://mustache\.github\.io/\)

### Inports:

**dict** :  

### Outports:

**text** : formatted string 

### Requires:

mustache

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: text\.RegexMatch(regex) <a name="text_RegexMatch"></a>

Apply the regex supplied as argument to the incoming text\.

If the regex matches, the text is routed to the 'match' output,
otherwise it is routed to the 'no\_match' output\.
If a \(single\) capture group is present, the captured result will
be routed to 'match' instead of the full match, but it the match
fails, the full input text will be routed to 'no\_match' just as
if no capture group was present\. Any additional capture groups
will be ignored\.

### Inports:

**text** : text to match 

### Outports:

**match** : matching text or capture if capture group present 

**no\_match** : input text if match fails 

### Requires:

regexp

[\[Top\]](#Calvin) [\[Module: text\]](#text)
***
## Actor: time\.Timestamp() <a name="time_Timestamp"></a>

Return the \(UTC\) time in seconds since Jan 1st 1970

Detailed information

### Inports:

**trigger** : any token 

### Outports:

**timestamp** : floating point number 

### Requires:

time

[\[Top\]](#Calvin) [\[Module: time\]](#time)
***
## Actor: time\.Datetime() <a name="time_Datetime"></a>

Return a dictionary with current date and time\.

The dictionary contains entries for:
century, year, month, day, hour, minute, second, timezone

### Inports:

**trigger** : any token 

### Outports:

**datetime** : dictionary 

### Requires:

time

[\[Top\]](#Calvin) [\[Module: time\]](#time)
***
## Actor: web\.LocalWeather() <a name="web_LocalWeather"></a>

Get current weather where runtime is located \(or think it is located\)

### Inports:

**trigger** : start fetching weather on any token 

### Outports:

**forecast** : weather at preconfigured city, or null on error 

### Requires:

weather\.local

[\[Top\]](#Calvin) [\[Module: web\]](#web)
***
## Actor: web\.TriggeredWeather(city) <a name="web_TriggeredWeather"></a>

Get current weather at selected destination, given as "city,country code", "city", or ",country code"

### Inports:

**trigger** : start fetching weather on any token 

### Outports:

**forecast** : weather at given city, or null on error 

### Requires:

weather

[\[Top\]](#Calvin) [\[Module: web\]](#web)
***
## Actor: web\.Twitter() <a name="web_Twitter"></a>

Post incoming tokens \(text\) as twitter status

### Inports:

**status** : A text \(with a maximum length\) 

### Requires:

web\.twitter\.post

[\[Top\]](#Calvin) [\[Module: web\]](#web)
***
## Actor: web\.Pushbullet(title) <a name="web_Pushbullet"></a>

Post incoming tokens \(text\) to runtime specific pushbullet channel with given title

### Inports:

**message** : A message 

### Requires:

web\.pushbullet\.channel\.post

[\[Top\]](#Calvin) [\[Module: web\]](#web)
***
## Actor: web\.LocationWeather() <a name="web_LocationWeather"></a>

Get current weather at selected destination, given as "city,country code", "city", or ",country code"

### Inports:

**location** : location to fetch weather from 

### Outports:

**forecast** : weather at given city, or null on error 

### Requires:

weather

[\[Top\]](#Calvin) [\[Module: web\]](#web)
***
