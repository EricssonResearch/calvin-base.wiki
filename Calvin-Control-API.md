# Calvin Control API
- __Get id of this calvin node__
```
    GET /id
    Response: node-id
```
- __List nodes in network (excluding self)__
```
    GET /nodes
    Response: List of node-ids
```
- __Get information on node node-id__
```
    GET /node/{node-id}
    Response:
    {
        "attributes": null,
        "control_uri": "http://<address>:<controlport>",
        "uri": "calvinip://<address>:<port>"
    }
```
- __Add calvin nodes to network__
```
    POST /peer_setup
    Body: {"peers: ["calvinip://<address>:<port>", ...] }
    Response: {"result": "OK"}
```
- __Get applications launched from this node__
```
    GET /applications
    Response: List of application ids
```
- __Get information on application application-id__
```
    GET /application/{application-id}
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
    Response: {"result: "OK"}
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
    Response: {"actor_id": <actor-id>}
```
- __Get list of actors on this runtime__
```
    GET /actors
    Response: list of actor ids
```
- __Get information on actor__
```
    GET /actor/{actor-id}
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
    Response: {"result": "OK"}
```
- __Some actor store statistics on inputs and outputs, this reports these. Not always present.__
```
    GET /actor/{actor-id}/report
    Repsonse: Depends on actor
```
- __Migrate actor to (other) node__
```
    POST /actor/{actor-id}/migrate
    Body: {"peer_node_id": <node-id>}
    Response: {"result": "ACK"}
```
- __DEPRECATED. Disables an actor__
```
    POST /actor/{actor-id}/disable
    Response: {"result": "OK"}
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
    Response: {"result": "OK"}
```
- __Sets a property of the port. Currently only fanout on outports is supported.__
```
    POST /set_port_property
    Body:
    {
        "actor_id" : <actor-id>,
        "port_type": <in/out>,
        "port_name": <port-name>,
        "port_property": <property-name>
        "value" : <property value>
    }
    Response: {"result": "OK"}
```
- __Compile and deploy a calvin script to this calvin node__
```
    POST /deploy
    Body:
    {
        "name": <application name>,
        "script": <calvin script>
    }
    Response: {"application_id": <application-id>}
```
- __Disconnect a port. If port felds are empty, all ports of the actor are disconnected__
```
    POST /disconnect
    Body:
    {
        "actor_id": <actor-id>,
        "port_name": <port-name>,
        "port_dir": <in/out>,
        "port_id": <port-id>
    }
    Response: {"result": "OK"}
```
- __Stop (this) calvin node__
```
    DELETE /node
    Response: {"result": "OK"}
```
- __Store value under index key__
```
    POST /index/{key}
    Body:
    {
        "value": <string>
    }
    Response: {"result": "true"}
```
- __Remove value from index key__
```
    DELETE /index/{key}
    Body:
    {
        "value": <string>
    }
    Response: {"result": "true"}
```
- __Fetch values under index key__
```
    GET /index/{key}
    Response: {"result": <list of strings>}
```
