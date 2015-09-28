
# Calvin Node Attributes
The Calvin node attributes specifies information that the user of Calvin can and should specify to simplify locating runtimes. 
The runtime itself will also (not yet implemented) populate attributes based on discoverable information.
The command line tool `csruntime` takes the node attribute data in JSON coded form, either on the command line or as a file.

    csruntime -n localhost --attr-file test_attr.json
    csruntime -n localhost --attr '{"indexed_public": {"owner": {"personOrGroup": "Me"}}}'

The python functions `start_node()` and `dispatch_node()` take the attributes as a python object.

The data structure is as follows:

    {
        'public': # Any public info stored in storage when requesting the node id
                { # TODO formalize these values, e.g. public key
                },
        'private': # Any configuration of the node that is NOT in storage, only kept in node
                { # TODO formalize these values, e.g. private key
                },
        'indexed_public': # Any public info that is also searchable by the index, also in storage with node id
                          # The index is prefix searchable by higher level keywords. It is OK to skip levels.
                          # This list is formal and is intended to be extended as needed
                {
                    'owner': {# The node's affilation
                        'organization': (reversed DNS) name of organisation,
                        'organizationalUnit': Sub-unit name,
                        'role': The title of owner e.g. 'Site owner', 'admin',
                        'personOrGroup': The name of the owner(s), e.g. person name or responsible group name
                    },
                    'address': # The node's (static) address
                        'country': ISO 3166-1 alpha2 coded country name string,
                        'stateOrProvince': ISO 3166-2 coded sub-country name string,
                        'locality': Name of e.g. city,
                        'street': Street name,
                        'streetNumber': String or number for street number,
                        'building': Some buildings have names (rather than number),
                        'floor': String or number specifying floor of building,
                        'room': String or number specifying room or flat name
                    },
                    'node_name': # The node's static easy identification
                        'organization': (reversed DNS) name of organisation,
                        'organizationalUnit': Sub-unit name,
                        'purpose': If specific purpose of node, e.g. test, production,
                        'group': Name of node group e.g. 'project' name,
                        'name': Name of node
                    },
                    'user_extra': # Any user specific extra attributes, as a list of lists with index words, not possible to skip levels
                }
    }
    
The indexed public values can be obtained by the `get_index()` function in `utils`, storage, or the corresponding control API `GET /index/{key}`. 
The index is prefix-searchable, which means that it is searchable by higher levels of keywords. For example for `node_name` index,
if only the `organization` keyword is specified when searching, a list with all nodes for that organization will be returned. When specifying the
node's attributes, skipping keyword levels means that the search must also skip that level to be able to find the expected result.

To format an index search string, an attribute resolver function is used:

    from calvin.utilities.attribute_resolver import format_index_string
    format_index_string(attr_obj, trim=True)
    
where the `attr_obj` should only contain ONE attribute e.g. 

    {'owner': {'organization': 'org.testorg', 'role':'admin'}}

alternatively the `attr_obj` is a tuple/list with one attribute e.g.:

    ('owner', {'organization': 'org.testorg', 'role':'admin'})

The trim parameter, when `true`, will remove trailing empty keys instead of including them. This allows the
prefix-search on the included higher level keys.

We want to extend the list of `indexed_public` formalized index keys as they are needed, and the `user_extra` is to be used scarcely.

# Application Deployment Requirements
A Calvin application (a calvin script) can have a corresponding deployment requirement specification. Currently there is no parser/compiler for the deployment script, thus the requirements have to be specified in a somewhat cumbersome JSON format. The requirements can be passed in as a file using the `cscontrol`
command line and the `--reqs` option:

    cscontrol <control uri> deploy --reqs <reqs> <calvin script>

Alternatively the control API can be used directly (should be used on the same node as the application has been started before any other commands which could affect the application are issued):

    POST /application/{application-id}/migrate
    Body: Requirements JSON-file

The structure of the JSON-file is shown here:

    {
        "reqs": 
            "requirements": {
                "<actor instance 1 name>": [ {"op": "<matching rule name>", 
                                              "kwargs": {<rule param key>: <rule param value>, ...},
                                              "type": either "+" or "-" for set selection or removal, respectively
                                              }, ...
                                           ], 
                ...
                            }
    }

The matching rules are implemented as plug-ins, intended to be extended. Current matching rules available are `current_node`, 
`all_nodes` and `node_attr_match`. The last rule takes an index parameter, which needs to be attribute formatted, e.g.

        {"op": "node_attr_match", 
         "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode1"}]}
         "type": "+"
        }

All rules must return a list of possible node ids to deploy on, no preference is attached to the order of the list.

Each actor instance can have several rules, hence the list of rules. A final set of possible nodes is built up from the returned result of the 
individual rules. A type "+" marks that a intersection is to made between final set and the individual rule's returned
nodes. Accordingly, for each rule with "+" the final section shrinks to only have the common nodes. A type "-" marks that the relative complement
of the individual rule in the final set should be made, in other words any returned nodes are impossible to deploy to, "subtracted" from
the final set. Note that only "-"-type rules will result in an empty set of possible nodes, i.e. there is no implied 'all but these.'

Since it is also neccessary to be able to express alternative rules, usually between a subset of the rules, a special 
matching rule exist, to first form a union between sub-rules. This is useful for e.g. alternative namings, ownerships,
or specifying either of two specific nodes. Such a rule looks as follows:

    {"op": "union_group",
     "requirements": [
                        {"op": "node_attr_match", 
                         "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode1"}]}
                        },
                        {"op": "node_attr_match", 
                         "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode2"}]}
                        }
                     ],
     "type": "+"
    }

As can be seen this rules does not have `kwargs` but instead have `requirements`. For consistency, it still has the 
`type`-field but it only makes sense to use "+". The `requirements` take a list of matching rules `op`-field and the `kwargs`-field.

# An Example

Here we show a short example which assumes you are working with a calvin script `myapp.calvin`:

    src : std.CountTimer()
    sum : std.Sum()
    snk : io.StandardOut()

    src.integer > sum.integer
    sum.integer > snk.token

and a deployment requirement JSON-file `myapp.deployjson`:

    {
        "groups": {"firstgroup": ["src", "sum"]},
        "requirements": {
            "src": [{"op": "union_group", 
                     "requirements": [{"op": "node_attr_match", 
                                       "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode1"}]}
                                       }, 
                                      {"op": "node_attr_match", 
                                       "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode2"}]}
                                       }],
                     "type": "+"
                    }, 
                    {"op": "current_node", 
                     "kwargs": {},
                     "type": "-"
                    }], 
            "sum": [{"op": "node_attr_match", 
                     "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode2"}]},
                     "type": "+"
                    }], 
            "snk": [{"op": "node_attr_match", 
                     "kwargs": {"index": ["node_name", {"organization": "org.testexample", "name": "testNode3"}]},
                     "type": "+"
                    }, 
                    {"op": "current_node", 
                     "kwargs": {},
                     "type": "-"
                    }]
                }
    }

First start 3 nodes with node attributes

    csruntime -n <ip-addr> -p 5000 -c 5001 -w 0 --attr '{"indexed_public": {"node_name": {"organization": "org.testexample", "name": "testNode1"}}}' &
    csruntime -n <ip-addr> -p 5002 -c 5003 -w 0 --attr '{"indexed_public": {"node_name": {"organization": "org.testexample", "name": "testNode2"}}}' &
    csruntime -n <ip-addr> -p 5004 -c 5005 -w 0 --attr '{"indexed_public": {"node_name": {"organization": "org.testexample", "name": "testNode3"}}}' &

Obviously replacing `<ip_addr>` with e.g. your local machine's ip addr.

Then deploy the application, assuming the above listed script and json files are in your current directory:

    cscontrol calvinip://<ip-addr>:5001 deploy --reqs myapp.deployjson myapp.calvin

(Replacing `<ip_addr>` with e.g. your local machine's ip addr.)
Now the application is first built-up on the `testNode1`-node and then the actors are migrated according to the requirements:`src` to `testNode2`, 
`sum` to `testNode2` and `snk` to `testNode3`.

For this to work the runtime storage has to be up and running. At times, it takes a while for the distributed hash table (DHT) to connect the nodes,
hence potentially you need to wait a second or two between starting the nodes and deploying the application. Also note that the ip-addresses used
above don't need to be the same as long as the DHT nodes can find each other, i.e. currently broadcast over ip can be sent and heard.
