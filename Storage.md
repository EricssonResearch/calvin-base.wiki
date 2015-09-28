# Storage
All Calvin runtimes uses a storage for information about nodes, actors, ports, etc. The default storage is a Distributed Hash Table (DHT),
but this is a plug-in and other storage solutions could be implemented. The storage can't be accessed directly instead the Calvin control API
could be used from outside of the runtime. This API utilizes the storage to respond to request about nodes, actors, index etc.

Internal to the runtime `calvin.runtime.north.storage` implements the interface.

The storage keeps all values as key addressable, i.e. like a dictionary.

## Distributed Hash Table
The DHT implementation is eventually consistent and stores the data on multiple nodes. So it should handle runtimes comming and going, but during tests it could be a bit extrem 
that a majority of the runtimes come and leave simultaneously. In normal operation it is rather expected that the majority of runtimes are long lived.

During test situations we have seen some issues with the DHT due to that runtimes responsible for a key changes so quickly that the key is not redistributed correctly.

## Configuration
Two configuration parameters exist `storage_start` and `storage_proxy` in the `global` section of the configuration

### Storage Start
Normally a runtime have an internal local storage and a remote (default the DHT). The internal local storage is flushed to the remote
when it is operational (started). The `storage_start` is default `true` and the storage is started, but could be configured to
`false` which prevents start and hence only the internal local storage is used.

This is useful when running on only a single runtime or - as we see in next section - when wanting to act as the sole storage server for storage proxy clients.

### Storage proxy
Normally this configuration is `None`/`null` which configures the storage to act as a potential storage proxy server. It will perform storage operations on behalf of
storage proxy clients that connect to it. When instead the `storage_proxy` is set to a runtime URI e.g. of the format `calvinip://<addr>:<port>` the runtime will
connect to this specified storage proxy server and use it as it's remote storage.

## Example Usage
When wanting to have a simple storage e.g. for small test. One runtime can be created with `storage_start` set to `false` to act as an internal only storage server:

    CALVIN_GLOBAL_STORAGE_START=false csruntime -n $IP_ADDR -p 5010 -c 5011 -w 0 &

Here `IP_ADDR` should be defined as the machine's ip address. We use the environment variable `CALVIN_GLOBAL_STORAGE_START` to override the default configuration.

Then other runtimes can be created referring to the first runtime as their storage proxy server.

    CALVIN_GLOBAL_STORAGE_PROXY=\"calvinip://$IP_ADDR:5010\" csruntime -n $IP_ADDR -p 5000 -c 5001 -w 0 &
    CALVIN_GLOBAL_STORAGE_PROXY=\"calvinip://$IP_ADDR:5010\" csruntime -n $IP_ADDR -p 5002 -c 5003 -w 0 &

Now all the storage is handled by the first runtime in its internal storage.

When instead developing on a constrained device just create the runtime with the `CALVIN_GLOBAL_STORAGE_PROXY`set to any other known
runtime that is not also a storage proxy client. Then the larger runtimes will by default setup the DHT between them and maintain the distributed storage.
