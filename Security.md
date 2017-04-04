# Security in Calvin

## Supported features

- Signature verification of applications (of pre-compiled code)
- Signature verification of actors (of pre-compiled code)
- Authentication of users using either local file or a RADIUS server
- Runtime authorization of applications, actors and control interface requests using attribute-based access control
- Access control post-instantiation of actor
- Certificate authentication of Distributed Hash Table (DHT) nodes, used as common storage (TODO: add information about this)
- TLS for transport security for runtime-to-runtime communication as well as for the control interface

## Missing features

- Identity management when migrating an actor into another domain
- Actor sandboxing
- Check actor type at target runtime in smart migration
- Encrypt JSON Web Token

# Step by step guide on how to setup security features in a security domain

1. Select a runtime to act as Certificate Authority for the domain, generate its credentials and runtime certificates for all runtime according to Section [Runtime keys and certificates](#runtime-keys-and-certificates).
2. Create code signer and sign applications and actors according to Section [Signing applications and actors](#signing-applications-and-actors)
3. Select a runtime to act as authentication server (potentially same runtime as is CA). Configure it and populate the users database according to Section [Authentication](#authentication)
4. Select a runtime to act as authorization server (potentially same runtime as is CA and/or authenticaiton server). Configure it and populate it with policies according to Section [Authorization](#authorization)
5. Enable transport layer security as described in Section [TLS](#tls)

# Runtime keys and certificates

All security features assume that runtime certificates and keys have been established. Currently, runtimes only trust runtimes within the same security domain, runtimes with a X.509 certificate signed by the same CA. Runtime certificates can be enrolled in different ways, common for them all is that a runtime specific enrollment password is required. The alternatives are:

1. [Setting up a Certificate Authority and enroll runtime certificate using csmanage](#setting-up-a-certificate-authority-and-enroll-runtime-certificate-using-csmanage)
2. [Automatic enrollment with configured CA control uri](#automatic-enrollment-with-configured-ca-control-uri)
3. [Automatic enrollment with automatic findig of CA via SSDP](#automatic-enrollment-with-automatic-findig-of-ca-via-ssdp)

After successfull enrollment, a folder structure similar to the example below should be in place. In the example, the follwing security services is running on the same device:
- Two runtimes are placed on the same device.
- One of the runtime acts as a Certificate Authority for the security domain called "testdomain".
- A code signer called "examplecodesigner" is created on the device.
- An idenity provider (authenticaiton services) is running on one of the runtimes

<pre>
~/.calvin/security
├── runtimes
│   ├── org.testexample----testnode1
│   │   ├── mine
│   │   │   └──69ff6db3-e160-429f-9a11-8f5d5d82f5ca.pem
│   │   ├── others
│   │   ├── private
│   │   │   └──private.key
│   │   └── openssl.conf
│   ├── org.testexample----testnode2
│   │   ├── mine
│   │   │   └──815f9e06-3bea-4582-af7a-bcec4d14a1ee.pem
│   │   ├── others
│   │   ├── private
│   │   │   └──private.key
│   │   └── openssl.conf
│   ├── truststore_for_signing
│   │   └── 93d58fef.0
│   └── truststore_for_transport
│       └── 6b5516ab.0
├── code_signers (only available if a code signer has been created on this device)
│   └── examplecodesigner
│       ├── new_signed_code
│       ├── private
│       │   ├── cs.key
│       │   └── cs_password
│       └── cscert.pem  (given name 93d58fef.* when exported)
├── identity_provider (manually created for the authentication server running on this device)
│   ├── groups.json
│   └── users.json
└── testdomain (only available if CA called testdomain is running on this device)
    ├── certs
    ├── crl
    ├── newcerts
    │   ├── 1001.pem  (temporary certificate file for testnode1)
    │   ├── 1002.pem  (temporary certificate file for testnode2)
    │   ├── 69ff6db3-e160-429f-9a11-8f5d5d82f5ca.pem  (certificate created for testnode1)
    │   ├── 815f9e06-3bea-4582-af7a-bcec4d14a1ee.pem  (certificate created for testnode2)
    │   ├── org.testexample----testNode1.csr
    │   ├── org.testexample----testNode1.csr.challenge_password
    │   ├── org.testexample----testNode2.csr
    │   └── org.testexample----testNode2.csr.challenge_password
    ├─── private
    │     ├── ca.key
    │     └── ca_password
    ├── cacert.pem    (given name 6b5516ab.* when exported)
    ├── enrollment_challenge_db.json
    ├── index.txt   (index of all created certificates)
    ├── index.txt.attr
    ├── openssl.conf
    └── serial  (serial number to be used for next to be created certificate)
</pre>

## Setting up a Certificate Authority and enroll runtime certificate using csmanage

Below follows a step by step guide for how to create a Certificate Authority; runtime credentials; a Certificate Signing Request in the runtime; and creating a certificate from the CSR. Note that there is an example bash script at calvin/test/security_test/generate_transport_certificates_realistic.sh for scripting the procedure below for multiple runtimes.

If no specific directory is supplied to the commands below, i.e., by using the "--dir" option. The credentials are stored under the default directory "~/.calvin/security/"

```
$ export DOMAIN_NAME=testdomain
$ export DIR=~/.calvin/testdir
$ csmanage ca create $DOMAIN_NAME --dir=$DIR
```

Export CA certificate into the runtimes truststore for transport security (which is shared for all runtime on the same device)

```
$ csmanage ca export $DOMAIN_NAME $DIR/runtimes/truststore_for_transport --dir=$DIR

expected output:
exported to:~/.calvin/testdir/runtimes/truststore_for_transport/fba18c26.0
```

The first step for the runtime is to create the runtime credentials, this creates a assymetric ECDSA key pair, an openssl config file and the basic folder structure for the runtime credentials. Optionally up to three hostname ca be supplied (this is only supported ont the develop branch as of now). If none are given, the hostname and the FQDN of the device will be set in the certificate.

```
$ export ATTRIBUTES='{"indexed_public":{"node_name":{"name":"testnode1","organization":"org.testexample"}}}'
$ csmanage runtime create $DOMAIN_NAME $ATTRIBUTES --hostnames="examplehostname1,examplehostname1.localdomain.com" --dir=$DIR

expected output:
node_name_start<org.testexample----testnode1>node_name_stop
```

Request a enrollment password for a runtime named "org.testexample----testnode1". Note that the password is randomly generated, and your output will differ from the value in the example below, i.e., "jYBfBDGFbFFwy#(qecfM"

```
$ csmanage ca enrollment_password $DOMAIN_NAME "org.testexample----testnode1" --dir=$DIR

expected output:
enrollment_password_start<jYBfBDGFbFFwy#(qecfM>enrollment_password_stop
```

The CA expects the enrollment password and the Certificate Signing Reqeust (CSR) to be sent as an encrypted blob. This is done as:

```
$ csmanage runtime encrypt_csr "org.testexample----testnode1" "jYBfBDGFbFFwy#(qecfM" --dir=$DIR

expected_output:
encr_csr_path_start<~/.calvin/testdir/runtimes/org.testexample----testnode1/org.testexample----testnode1.csr.encrypted>encr_csr_path_stop
```

Sign a CSR. Note that the name of the certificate is the runtime id, which is randomly generated and will differ from invocation to invocation:

```
$ csmanage ca signCSR $DOMAIN_NAME ~/.calvin/testdir/runtimes/org.testexample----testnode1/org.testexample----testnode1.csr.encrypted --dir=$DIR

expected output:
signed_cert_path_start<~/.calvin/testdir/testdomain/newcerts/5c50e0f5-9fcf-4f21-98e4-c624458c932b.pem>signed_cert_path_stop
```

Import certificate for the runtime to use

```
$ csmanage runtime import "org.testexample----testnode1" "~/.calvin/testdir/testdomain/newcerts/5c50e0f5-9fcf-4f21-98e4-c624458c932b.pem" --dir=$DIR

expected output:
cert_path_start<~/.calvin/testdir/runtimes/org.testexample----testnode1/mine/5c50e0f5-9fcf-4f21-98e4-c624458c932b.pem>cert_path_stop
```

Now everything should be set for the runtime to use the credentials. If a custom directory is used for storing the credentials, like in the example above, the location also need to be configured in the calvin configuration file.

```
{
    "security": {
        "security_dir": "~/.calvin/testdir/runtimes"
        }
    }
}
```

## Automatic enrollment with configured CA control uri 

It is possible to have the runtime automatically contact the CA over the control interface and request a certificate. A runtime acts as a CA if the following flag is set in the calvin configuration:

```
{
    "security": {
        "certificate_authority": "True"   
        }
    }
}
```
If the CA flag is set, the runtime will automatically generate CA credentials if not found during first startup. Similarly, the runtime operating a CA will also generate a valid runtime certificate for itself directly at first startup.

The prerequisit for a runtime not operating as a CA, is that the enrollment password is configured in the calvin configuration file. See [enrollment using csmanage](#setting-up-a-certificate-authority-and-enroll-runtime-certificate-using-csmanage) for details on how to use csmanage to query a password for a runtime (given the runtime name). Additonally, the CA control uri of a CA can be configured, below is an example configuration file:

```
{
    "security": {
        "certificate_authority_control_uri": "https://<hostname of Calvin runtime running CA>:<control port of runtime running CA>"
        "enrollment_password": "jYBfBDGFbFFwy#(qecfM"
        }
    }
}
```

The credentials directory is created with the following structure

## Automatic enrollment with automatic findig of CA via SSDP

As an alternative, when using DHT or SecureDHT, automatic certificate bootstrapping is supported. As mentioned [in previous section](#automatic-enrollment-with-configured-ca-control-uri), it is possible to configure the nodeid of the CA runtime in the configuration file. If this is not done, the runtime will try to find a CA using SSDP and automatically try all found CAs until one is found. The storage option Proxy storage does currently not support SSDP, and hence not the automatic discovery of CAs either. Below is the only configuration needed for a runtime using automatic enrollment over SSDP

```
{
    "global": {
        "storage_type": "dht/securedht" #If not specified, default storage type is dht
    },
    "security": {
        "enrollment_password": "jYBfBDGFbFFwy#(qecfM"   
        }
    }
}
```

### Challenge Password

The Certificate Authority now requires a challenge password appended to a Certificate Signed Request (CSR) for authorization of the CSR. The CSR and the password is then encrypted as a blob and sent to the CA, simlar to SCEP (the python OpenSSL and crypto packages does not support parsing the Attribute extension fields in CSR, hence we append the password to the CSR instead of settingin it in the CSR). Currently, the CA also always requires TLS (without client authentication) for enrollment requests over the control interface. A future improvements is to instead fully implement the Enrollment over Secure Transport (EST) protocol and skip the current blob encryption of the CSR.

# Authentication

Before an application is started, the user is authenticated. If the authentication is successful, subject attributes (e.g. first name and last name) will be returned and included in future authorization requests.

The subject attributes as well as password are stored in the users_db.json file, default location is ~/.security/identity_provider/users.json. Similarly, a groups file is by default stored at ~/.security/identity_provider/groups.json. Below is the content of an example file for usernames/passwords and subject attributes :

```
{
    "users_db": [
        {
            "username": "user1",
               "attributes": {
                "age": "11",
                "last_name": "Andersson",
                "first_name": "Anders",
                "address": "Mobilvagen 1"
            },
            "password": "$pbkdf2-sha256$200000$FAKg1BqDkNI6J2QsRUip1Q$2DfZLQd5WWTQd6808vKGBbmsuX32LzptdYEoEMcpsOU"
        },{
            "username": "user2",
            "attributes": {
                "age": "22",
                "last_name": "Beritsdotter",
                "first_name": "Berit",
                "groups": ["admin", "Ericsson Lund"],
                "address": "Mobilvagen 1"
            },
            "password": "$pbkdf2-sha256$200000$ZQxByDkHQChF6J0zxvi/1w$xBpJQ4IctZ0gx9FiuIV3LrOqpas/7NwJjBSl1K2rgJ8"
        }
    ]
}
```

And a groups file may look like:

```
{
    "admin": {
        "organization": "Ericsson",
        "organizationalUnit":"IT deparment"
    },
    "Ericsson Lund": {
        "organization": "Ericsson1",
        "location": "Lund",
        "address": "Mobilvagen 1"
    }
}
```

A user can be added to the users file either by directly inserting the user in the file, or by using the REST interface as described in [Authentication database management](#db_management). If the runtime at startup finds a password in cleartext, the password is hashed and replaced in the users.json file with the correspoding PBKDF2 value.

The credentials are supplied when deploying an application (credentials for multiple domains may be supplied):

```
$ cscontrol http://localhost:5030 deploy calvin/examples/sample-scripts/test1.calvin --credentials '{"testdomain":{"user": "user1", "password": "pass1"}}'
```

## Authentication database management 

The user and groups database utilized for authentication by the authentication server is managed via a REST interface. The support is rather limited currently, there is no support for adding a single user, the entire file need to be updated.

Fetch users database:

```
curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://localhost:5030/authentication/users_db
```

Write a new set of users to the data base file:

```
curl -X PUT -H "Content-Type: application/json" -d '{"users_db":[{"username":"user1","attributes":{"age":"11","last_name":"Andersson","first_name":"Anders","address": "Sabelgranden 7"},"password":"pass1"},{"username":"user2","attributes":{"age":"22","last_name":"Beritsdotter","first_name":"Berit","groups":["admin", "Ericsson Lund"],"address": "Sabelgranden 7"},"password":"pass2"}]}' -i http://localhost:5030/authentication/users_db
```

Note that if the authorization policy has restrictions on the control_interface of the runtime serving as an authorization server, user credentials for a user allowed to manage the users_db and the groups_db need to be supplied also. In the current release, this is only applicable for commands based on PUT, and expects the credentials to be sent in the data. However, in the next release this will be changed so that it is required also for GET and the credentials are then to be sent in the header.

# Authorization 

The same authorization framework is used to control access to all resources in Calvin. Both for accessing the control interface of runtimes as well as controling who/what/when is allowed to execute actors/applications on which runtimes and which resources they are allowed to use.

## Authorization of control interface requests

An example policy that would give a user with first name "Admin" full access to all of the control interface functionality, e.g., updating security policies, the user database including passwords etc is given below:

```
{
    "id": "policy0",
    "description": "Security policy for user0 (Admin) which has full access to the control interface of all runtimes",
    "rule_combining": "permit_overrides",
    "target": {
        "subject": {
            "control_interface": ".*"
        }
    },
    "rules": [
        {
            "id": "policy0_rule0",
            "description": "Give Admin full access to the control interface of testNode0",
            "effect": "permit",
            "target":{
                "subject":{
                    "first_name":["Admin"],
                    "control_interface":".*"
                }
            }
        }
    ]
}
```

Another more restrictive policy only allowing Anders and Berit to deploy applications but nothing else is given below:

```
{
    "id": "policy1",
    "description": "Security policy for user1 (Anders)",
    "rule_combining": "permit_overrides",
    "target": {
        "subject": {
            "first_name":["Anders","Berit"]
        }
    },
    "rules": [
        {
            "id": "policy1_rule0",
            "description": "Control interface",
            "effect": "permit",
            "target": {
                "subject": {
                    "control_interface":["handle_deploy"]
                }
            }
        }
    ]
}
```

## Authorization of application/actor access to resources

After the authentication, the application signature is verified and an authorization request is sent if the verification is successful. Similarly, the actor signature is verified before an actor is instantiated and an authorization request is sent after a successful verification. The authorization request includes authenticated subject attributes (e.g. `first_name`, `last_name`, `application_signer`/`actor_signer`) and the id of the runtime. For actor authorization requests, a list of [required runtime functionality](https://github.com/EricssonResearch/calvin-base/wiki/Capabilities-&-Requirements) is also included in the request.

Request example:

```
{
    "subject": {
        "first_name": "Tomas",
        "last_name": "Nilsson",
        "actor_signer": "signer"
    },
    "action": {
        "requires": ["runtime", "calvinsys.events.timer"]
    },
    "resource": {
        "node_id": "a77c0687-dce8-496f-8d81-571333be6116"
    }
}
```

When a runtime is started, the [runtime attributes](https://github.com/EricssonResearch/calvin-base/wiki/Application-Deployment-Requirement) are sent to the authorization server, which means that it is enough to send the runtime id in future authorization requests instead of all the runtime attributes.

Start a runtime and specify attributes for the runtime:

```
$ csruntime --host localhost --controlport 5030 --port 5031 --attr '{"indexed_public": {"owner": {"organization": "com.ericsson"}, "address": {"country": "SE"}, "node_name": {"organization": "com.ericsson", "name": "testNode"}}}'
```

Runtime registration example (information sent to the authorization server):

```
{
    "node_name.name": "testNode",
    "node_name.organization": "com.ericsson",
    "owner.organization": "com.ericsson",
    "address.country": "SE"
}
```

Policies are used to return an access decision for the authorization request. Possible decisions are _permit_, _deny_, _indeterminate_, _not_applicable_. If the policy for example denies access to any of the actor requirements, the actor will not be allowed to execute on that particular runtime. It may instead be migrated to another runtime or stay as a shadow actor until a runtime suitable for migration is found.

A policy matches the request if the request attributes match the attributes in the `target` section of the policy. The attribute values in the policy target can include regular expressions and a list of many alternative values (see policy example below). Policies without target match all requests. If many policies match the request, the policy decisions are combined according to the `policy_combining` algorithm in the configuration.

A policy has one or many `rules` where the rule `effect` is either `permit` or `deny`. The `rule_combining` value (`permit_overrides` or `deny_overrides`) determines how the rule decisions are combined to get a policy decision.

A rule may have a `target` section in the same way as the entire policy to specify for which requests it is valid. The `condition` section of a rule can be used to specify more advanced conditions for the rule. Attribute values in the request can be compared to values in the policy or other attributes in the request using different functions.

The following options can be used as `function` for the conditions:

- `equal`
- `less_than_or_equal`
- `greater_than_or_equal`
- `not_equal`
- `and`
- `or`

For `and` and `or`, _at least_ two `attributes` need to be specified as function arguments (the result of another function can be used as argument, see policy example below). The other functions require _exactly_ two `attributes` as function arguments. Regular expressions and a list of many alternative attribute values may be used. A string that starts with `attr:` is a reference to the attribute value in the request, e.g. `attr:resource:address.country`. Missing attributes, i.e. referenced attributes that are not found in the request, are fetched from a _Policy Information Point_ if possible (e.g. the current date in the example below).

Policy example:

```
{
    "id": "policy1",
    "description": "Security policy for user 'Tomas' or 'Gustav'
                    'Nilsson' with actor signed by 'Ericsson'.",
    "rule_combining": "permit_overrides",
    "target": {
        "subject": {
            "first_name": ["Tomas", "Gustav"],
            "last_name": "Nilsson",
            "actor_signer": "Ericsson"
        }
    },
    "rules": [
        {
            "id": "policy1_rule1",
            "description": "Permit access to 'calvinsys.events.timer',
                            'calvinsys.io.*' and 'runtime' between
                            09:00 and 17:00 if condition is true.",
            "effect": "permit",
            "target": {
                "action": {
                    "requires": ["calvinsys.events.timer", "calvinsys.io.*",
                                 "runtime"]
                }
            },
            "condition": {
                "function": "and",
                "attributes": [
                    {
                        "function": "equal",
                        "attributes": ["attr:resource:address.country",
                                       ["SE", "DK"]]
                    },
                    {
                        "function": "greater_than_or_equal",
                        "attributes": ["attr:environment:current_date",
                                       "2016-03-04"]
                    }
                ]
            },
            "obligations": [
                {
                    "id": "time_range",
                    "attributes": {
                        "start_time": "09:00",
                        "end_time": "17:00"
                    }
                }
            ]
        }
    ]
}
```

The value of `actor_signer` or `application_signer` corresponds to the _Common Name_ (CN) of a _X.509 certificate_, and only certificates stored in the truststore are applicable. If the value is `__unsigned__`, applications or actors that are not signed will be permitted.

For the list of actor requirements (`requires`), `runtime` is used to denote basic runtime execution access, but without access to specific _calvinsys_ functionality. It is possible to grant access to a particular functionality, e.g. `calvinsys.media.camera`, or to all the media related functionality, e.g. `calvinsys.media.*`.

Post-instantiation access control for actors can be used to make it possible to grant access for example only during a certain time period of the day (see `obligations` in the policy example above). When access is denied, the runtime will automatically try to migrate the actor to another runtime where the actor has permission to run.

When external authorization is used (see configuration settings in Section [Security configuration](#security-configuration), certificates are needed to verify signed [JSON Web Tokens](https://jwt.io/) (JWT) that contain the authorization request/response. Another runtime that can act as authorization server must have `"accept_external_requests": true` in the security configuration. The authorization will only work if both the authorization server runtime and the runtime that sends the authorization request have the certificate of the other runtime in their ~/.calvin/security. If not already locally stored by the runtime, the target certificate is fetched from storage automatically.


## Policy management

The [Calvin Control API](https://github.com/EricssonResearch/calvin-base/wiki/Calvin-Control-API) can be used for policy management (create, update, delete policies, etc.).

Note that the the Controle API requires that the policies are named according ot the format `POLICY_<hash value>.json`, e.g., `POLICY_60b75549-ee00-4ff4-9c02-223853120b95.json`.

# Signing applications and actors

Applications and actors are signed using the `csmanage` tool.

Create a code signer certificate and add it to the truststore:

```
$ csmanage code_signer create --org "signerOrganization" --name "signer"
```

Sign the application (.calvin file) or actor (.py file):

```
$ csmanage sign --org "signerOrganization" --file "path/file.calvin"
```

A signature file is created with the name `filename.sign.<cert-hash>` in the same directory as the file that was signed. The certificate hash is used to find the correct certificate in the truststore folder (`signature_trust_store` in the configuration, see above), where the certificate name is `<cert-hash>.0`.

# Transport Layer Security

Currently the only transport layer security that is supported is TLS (note that the authentication and authorization frameworks do additionally use object security for tranported objects, currently only integrity protection is used). TLS can be enabled independently on the runtime-to-runtime interface repsectively for the control interface. TLS for runtime-to-runtime communication can be enabled by including the following flag in a calvin configurations file:

```
{
    "security": {
        "runtime_to_runtime_security": "tls"
    }
}
```

Similarly, TLS for the control interface can be enabled by including the following flag in a calvin configurations file:

```
{
    "security": {
        "control_interface_security": "tls"
    }
}
```

The framework assumes that runtime certificates credentials have been created and a certificate has been created by a Certificate Authority, the same certificates are used for transport security as for the secure DHT implementation. All runtimes on the same device share truststore for trusted CAs, currently only one CA is supported. The truststore can be found at `<path to security_dir>/runtimes/truststore_for_transport/`.

Runtime certificates contain both the hostname and the calvin node name in the subjectAltNames section of X509 certificates. The python request package used by the test framework will require that the hostname of the node matches the certificate. Twisted is more flexible, and allows us to during normal operation instead match the certificate with the node name.

# Security configuration

This section describes what security configuration that can be made in the Calvin configurations. 

By default, all security features are disabled, but this will likely change in future releases. Different features can be enabled by using different configuration flags in a _calvin.conf file.

Example:

```
{
    "security": {
        "security_conf": {
            "comment": "Security settings with access control enabled",
            "authentication": {
                "procedure": "local",
                "identity_provider_path": "~/.calvin/security/identity_provider"
            },
            "authorization": {
                "procedure": "external",
                "server_uuid": "7d6444ef-a186-4f77-95e6-26a9a18f75fa"
            }
        },
        "domain_name": "testdomain"
    }
}
```

The `security_conf` section contains information about authentication and authorization. Details for the `security` section:

- `domain` -- name of the security domain, i.e., CA name, of which the runtime is a part of
- `control_interface_security` -- Select security transport mechanism for control interface. Currently supported values are ["tls", None]. TLS is configured to require certificate based client authentication using, i.e., both runtimes communicating need keys and certificates signed by the same CA.
- `runtime_to_runtime_security` -- Select security transport mechanism for protection of application data sent between runtime. Currently supported values are ["tls", None]. TLS is configured to require certificate based client authentication using, i.e., both runtimes communicating need keys and certificates signed by the same CA.
- `security_dir` -- The directory where to store runtime credentials if other than default, default is ~/.calvin/security.
- `enrollment_password` -- Password from the CA that is used for authorization of the CSR sent from the runtime to the CA runtime. Used when certificates are enrolled according to [Automatic enrollment with configured CA control uri](#automatic-enrollment-with-configured-ca-control-uri) or [Automatic enrollment with automatic findig of CA via SSDP](#automatic-enrollment-with-automatic-findig-of-ca-via-ssdp)
- `certificate_authority_control_uri` -- The control uri of the runtime running the CA service, used when enrolling certificates according to [Automatic enrollment with configured CA control uri](#automatic-enrollment-with-configured-ca-control-uri).
- `security_conf` section:
  - `authentication` -- configuration of user authentication.
    - `procedure` -- authentication procedure, currently `local`, `external`, and `radius` are supported.
      - `local` means that local authentication is used, i.e. usernames, passwords and subject attributes are stored in the file `users.json` in the `identity_provider_path` directory on the same machine as the runtime..
      - `external` means that another runtime acts as authentication server and performs the authentication on behalf of this runtime.
      - `radius` means using requests to a RADIUS server, which verifies username/password and replies with subject attributes.
    - `identity_provider_path` -- Only used when procedure is `local`. The path to the directory with the JSON file containing usernames, passwords and subject attributes.
    - `server_uuid` -- Only used when procedure is `external`. The uuid for the runtime that is used as authentication server.
    - `server_ip` -- Only used when procedure is `radius`. The IP address of the RADIUS server.
    - `secret` -- Only used when procedure is `radius`. The shared secret between the RADIUS client and the RADIUS server.
  - `authorization` -- configuration of authorization (attribute-based access control).
    - `procedure` -- authorization procedure, currently `local` and `external` are supported.
      - `local` means that local authorization is used, i.e. policies are stored in JSON files in the `policy_storage_path` directory on the same machine as the runtime.
      - `external` means that another runtime act as authorization server and performs the authorization on behalf of this runtime.
    - `policy_storage_path` -- Only used when procedure is `local`. The directory where the policy files are stored. Default value: `~/.calvin/security/policies`.
    - `policy_combining` -- Only used when procedure is `local`. Default value: `permit_overrides`.
      - `permit_overrides` means that if multiple policies match the request and at least one of them returns _permit_, the access decision will be _permit_.
      - `deny_overrides` means that if multiple policies match the request and at least one of them returns _deny_, the access decision will be _deny_.
    - `accept_external_requests` -- Only used when procedure is `local`. Boolean (true/false) indicating if the runtime accepts authorization requests from other runtimes, i.e. can act as authorization server for other runtimes.
    - `server_uuid` -- Only used when procedure is `external`. The uuid for the runtime that is used as authorization server.
