# Port Properties 
This page list the port properties that can be specified in a Calvinscript.
* `tag`
* `routing`
* `queue_length`

## tag
Specifies a tag on e.g. an outport that can be retrived with certain inport routing properties.
The property can be applied on both in- and out-ports.
Argument type is string.

    <actor-instance>.<port-name>[in/out](tag=<string>)

## routing
Routing decides how tokens are routed out or in of a port.
The direction of the port the property can be applied on is decided by the arguments.
Argument type is category.

    <actor-instance>.<port-name>[in/out](routing=<category>)

* `"round-robin"`: Route each tokens to one peer in a round-robin schedule. The argument can be applied on out-ports.

* `"balanced"`: Route each tokens to one peer based on queue length. The argument can be applied on out-ports.

* `"fanout"`: The default routing of all tokens to all peers with specific name. The argument can be applied on out-ports.

* `"default"`: The default routing of all tokens to all peers. The argument can be applied on out-ports.

* `"collect-tagged"`: 
                    Collect tokens from multiple peers, actions see
                    them individually as {<tag>: token}. Use property tag on
                    a connected outport otherwise tag defaults to port id.
                     The argument can be applied on in-ports.

* `"collect-unordered"`: 
                    Collect tokens from multiple peers, actions see
                    them individually in without order between peers.
                     The argument can be applied on in-ports.

* `"random"`: Route each tokens to one peer in a random schedule. The argument can be applied on out-ports.

* `"collect-any-tagged"`: 
                    Collect tokens from multiple peers, actions see
                    them as one token {<tag1>: <token1>, ... <tagN>: <tokenN>}. The collected
                    token is available when any of the peers have delivered tokens.
                    Use property tag on a connected outport otherwise tag defaults to port id.
                     The argument can be applied on in-ports.

* `"collect-all-tagged"`: 
                    Collect tokens from multiple peers, actions see
                    them all as one token {<tag1>: <token1>, ... <tagN>: <tokenN>}.
                    Use property tag on a connected outport otherwise tag defaults to port id.
                     The argument can be applied on in-ports.

## queue_length
Specifies the minimum number of tokens that the queue can hold.
The property can be applied on both in- and out-ports.
Argument type is scalar.

    <actor-instance>.<port-name>[in/out](queue_length=<scalar>)

