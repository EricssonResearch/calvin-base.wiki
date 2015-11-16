# Calvin Control API
- __Get documentation in 'raw' format for actor or module at {path}__
```
    GET /actor_doc {path}
    Path is formatted as '/{module}/{submodule}/ ... /{actor}'.
    If {path} is empty return top-level documentation.
    See DocumentStore help_raw() for details on data format.
    Response status code: OK
    Response: dictionary with documentation
```
- __Get id of this calvin node__
```
    GET /id
    Response status code: OK
    Response: node-id
```
- __List nodes in network (excluding self) known to self__
```
    GET /nodes
    Response status code: OK
    Response: List of node-ids
```
- __Get information on node node-id__
```
    GET /node/{node-id}
    Response status code: OK or NOT_FOUND
    Response:
    {
        "attributes": {...},
        "control_uri": "http://<address>:<controlport>",
        "uri": "calvinip://<address>:<port>"
    }
```
- __Add calvin nodes to network__
```
    POST /peer_setup
    Body: {"peers: ["calvinip://<address>:<port>", ...] }
    Response status code: OK or SERVICE_UNAVAILABLE
    Response: {<peer control uri>: [<peer node id>, <per peer status>], ...}
```
- __Get applications launched from this node__
```
    GET /applications
    Response status code: OK
    Response: List of application ids
```
- __Get information on application application-id__
```
    GET /application/{application-id}
    Response status code: OK or NOT_FOUND
    Response:
    {
         "origin_node_id": <node id>,
         "actors": <list of actor ids>
         "name": <name or id of this application>
    }
```
- __Stop application (only applications launched from this node)__
```
    DELETE /application/{application-id}
    Response status code: ACCEPTED
    Response: none
```
- __Create a new actor__
```
    POST /actor
    Body:
    {
        "actor_type:" <type of actor>,
        "args" : { "name": <name of actor>, <actor argument>:<value>, ... }
        "deploy_args" : {"app_id": <application id>, "app_name": <application name>} (optional)
    }
    Response status code: OK or INTERNAL_ERROR
    Response: {"actor_id": <actor-id>}
```
- __Get list of actors on this runtime__
```
    GET /actors
    Response status code: OK
    Response: list of actor ids
```
- __Get information on actor__
```
    GET /actor/{actor-id}
    Response status code: OK or NOT_FOUND
    Response:
    {
        "inports": list inports
        "node_id": <node-id>,
        "type": <actor type>,
        "name": <actor name>,
        "outports": list of outports
     }
```
- __Delete actor__
```
    DELETE /actor/{actor-id}
    Response status code: OK or NOT_FOUND
    Response: none
```
- __Some actor store statistics on inputs and outputs, this reports these. Not always present.__
```
    GET /actor/{actor-id}/report
    Response status code: OK or NOT_FOUND
    Response: Depends on actor
```
- __Migrate actor to (other) node__
```
    POST /actor/{actor-id}/migrate
    Body: {"peer_node_id": <node-id>}
    Response status code: OK, INTERNAL_ERROR or NOT_FOUND
    Response: none
```
- __Apply deployment requirements to actors of an application and initiate migration of actors accordingly__
```
    POST /application/{application-id}/migrate
    Body:
    {
        "reqs":
           {"groups": {"<group 1 name>": ["<actor instance 1 name>", ...]},  # TODO not yet implemented
            "requirements": {
                "<actor instance 1 name>": [ {"op": "<matching rule name>",
                                              "kwargs": {<rule param key>: <rule param value>, ...},
                                              "type": "+" or "-" for set intersection or set removal, respectively
                                              }, ...
                                           ],
                ...
                            }
           }
    }
    
    The matching rules are implemented as plug-ins, intended to be extended.
    The type "+" is "and"-ing rules together (actually the intersection of all
    possible nodes returned by the rules.) The type "-" is explicitly removing
    the nodes returned by this rule from the set of possible nodes. Note that
    only negative rules will result in no possible nodes, i.e. there is no
    implied "all but these."
    
    A special matching rule exist, to first form a union between matching
    rules, i.e. alternative matches. This is useful for e.g. alternative
    namings, ownerships or specifying either of two specific nodes.
        {"op": "union_group",
         "requirements": [list as above of matching rules but without type key]
         "type": "+"
        }
    Other matching rules available is current_node, all_nodes and
    node_attr_match which takes an index param which is attribute formatted,
    e.g.
        {"op": "node_attr_match",
         "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode1"}]}
         "type": "+"
        }
    Response status code: OK, INTERNAL_ERROR or NOT_FOUND
    Response: {"placement": {<actor_id>: <node_id>, ...}}
```
- __DEPRECATED. Disables an actor__
```
    POST /actor/{actor-id}/disable
    Response status code: OK or NOT_FOUND
    Response: none
```
- __Connect actor ports__
```
    POST /connect
    Body:
    {
        "actor_id" : <actor-id>,
        "port_name": <port-name>,
        "port_dir": <in/out>,
        "peer_node_id": <node-id>,
        "peer_actor_id": <actor-id>,
        "peer_port_name": <port-name>,
        "peer_port_dir": <out/in>
    }
    Response status code: OK, BAD_REQUEST, INTERNAL_ERROR or NOT_FOUND
    Response: {"peer_port_id": <peer port id>}
```
- __Sets a property of the port.__
```
    POST /set_port_property
    Currently only fanout on outports is supported.
    Body:
    {
        "actor_id" : <actor-id>,
        "port_type": <in/out>,
        "port_name": <port-name>,
        "port_property": <property-name>
        "value" : <property value>
    }
    Response status code: OK or NOT_FOUND
    Response: none
```
- __Compile and deploy a calvin script to this calvin node__
```
    POST /deploy
    Body:
    {
        "name": <application name>,
        "script": <calvin script>
    }
    Response status code: OK or INTERNAL_ERROR
    Response: {"application_id": <application-id>,
               "actor_map": {<actor id>: <actor name with namespace>, ...}}
```
- __Disconnect a port.__
```
    POST /disconnect
    If port fields are empty, all ports of the actor are disconnected
    Body:
    {
        "actor_id": <actor-id>,
        "port_name": <port-name>,
        "port_dir": <in/out>,
        "port_id": <port-id>
    }
    Response status code: OK, INTERNAL_ERROR or NOT_FOUND
    Response: none
```
- __Stop (this) calvin node__
```
    DELETE /node
    Response status code: ACCEPTED
    Response: none
```
- __Store value under index key__
```
    POST /index/{key}
    Body:
    {
        "value": <string>
    }
    Response status code: OK or INTERNAL_ERROR
    Response: none
```
- __Remove value from index key__
```
    DELETE /index/{key}
    Body:
    {
        "value": <string>
    }
    Response status code: OK or INTERNAL_ERROR
    Response: none
```
- __Fetch values under index key__
```
    GET /index/{key}
    Response status code: OK or NOT_FOUND
    Response: {"result": <list of strings>}
```
- __Fetch value under prefix-key__
```
    GET /storage/{prefix-key}
    Response status code: OK or NOT_FOUND
    Response: {"result": <value>}
```
- __Store value under prefix-key__
```
    POST /storage/{prefix-key}
    Body:
    {
        "value": <string>
    }
    Response status code: OK or INTERNAL_ERROR
    Response: none
```
- __Request for information about the communication options available on url__
```
    OPTIONS /url
    Response status code: OK
    Response: Available communication options
```
