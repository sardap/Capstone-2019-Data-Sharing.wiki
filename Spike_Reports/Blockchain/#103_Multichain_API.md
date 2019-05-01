# Spike #103 - Multichain API

>*Ahmad Bin Amzah – 01/05/2019*

## Goals / Deliverables

- Select the best language to use in an API
- Deploying data stream with an API

## Technologies, Tools and Resources Used

- Multichain Documentation
- Forums

## What we found out

Multichain offers a JSON-RPC API that can be used to access and manage the blockchain remotely. There are several different methods to access and execute Multichain API calls. One of them involves using third-party libraries which provides convenient wrappers that enable applications to interact with Multichain. All third-party libraries provide basic blockchain API calls such as ```getaddress```, ```getinfo```, etc. However, a majority of them do not support the creation and implementation of Smart Filters which is vital to this project. Fortunately, there are methods that do not require the use of third-party libraries.

### Using POST to execute Multichain API calls

Multichain API calls can be sent via a POST request to the Multichain Blockchain which can be done by any language that supports REST calls and HTTP basic authentication. There are several requirements to use this method;

1. Acquire the IP address of the node instance and the RPC port which is obtained via running the command ```multichain-cli [chain-name] getblockchaininfo``` under "default-rpc-port".
2. Acquire the RPC username and password obtained by reading the file ```multichain.conf``` in the ```~/.multichain/[chain-name]/``` directory.
3. Allow RPC connections by adding the ```rpcallowip=``` setting to the ```multichain.conf``` and specifying the IP addresses permitted to make RPC connections to Multichain. Although it is advised not to use "0.0.0.0/0" to allow any address to make connections, for the purposes of testing, this can make it easier seeing as we are working on a prototype.

After fulfilling the requirements, HTTP basic authentication with the RPC username and password to the appropiate IP address and RPC port could be used with an API to send JSON which will execute Multichain JSON-RPC calls listed [here](https://www.multichain.com/developers/json-rpc-api/). JSON would be stored in the POST body in the format;

```javascript
{"method":"create","params":["stream1","false"],"id":123,"chain_name":"chain1"}
```

This is the same as using the command-line to execute the API command ```multichain-cli chain1 create stream1 false```, which will create a stream to the blockchain named "stream1".