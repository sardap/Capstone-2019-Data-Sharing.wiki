# Spike #178 - Creating and Deploying Smart Filters

>*Ahmad Bin Amzah – 31/08/2019*

## Goals / Deliverables

- Create most basic chain code
	- How to deploy
	- How to apply to data streams
	- Basic chain code rules

## Technologies, Tools and Resources Used

- Multichain Documentation

## What we found out

In Multichain, Smart Filters are a piece of code embedded in the blockchain that allows rules to be defined regarding the validity of transactions or stream items, with Smart Filters being written in JavaScript. Multichain supports two types of Smart Filters; Transaction filters and Stream filters. Transaction filters define rules about whether a transaction is valid by examining transaction's input, outputs and metadata. Stream filters define whether a stream item is valid by examining data together with the item's publishers and keys.

### Creating Smart Filters
Smart Filters are written in JavaScript with access to call backs such as ```getassetinfo()``` and ```getfiltertransaction()```. More information about callbacks filters can use are listed [here](https://www.multichain.com/developers/smart-filters/). The following is an example of a simple transaction filter that rejects transactions with less than one outputs;

```javascript
function filtertransaction()
{
    var tx=getfiltertransaction();
    return check(item);
}

function check(tx)
{
	if (tx.vout.length<1)
        return "At least one output required";
}
```

Smart Filters have to include function names of either ```filtertransaction()``` or ```filterstreamitem()``` depending on what type of filter is used. If a non-empty string is returned, the transaction or stream item is rejected. Additionally, filter functions obtain information via the use of callbacks rather than function parameters.

Certain JavaScript features are omitted from filter code including;
- Checking the time - ````Date.now()```` returns as undefined
- Random numbers - ````Math.random()````returns as undefined
- Complex math functions - ````Math.sin()```` and many others returns as undefined
- External services - No access to network, disk or other processes
- Multi-threading - all code execute sequentially

To enable Smart Filters on data streams, Stream filters can be used to define rules of whether a stream item is valid and are independently checked by every node when retrieving data from a stream. Transaction filters can also be utilised to apply rules to any stream item in any transaction.

### Deploying Smart Filters

To deploy transaction filters using multichain-cli;

1. Create a transaction filter by entering the command: <br />
```create txfilter [filter-name] '{}' '[javascriptcode]'```
<br />E.g.<br />
```create txfilter filter1 '{}' 'function filtertransaction(){var tx=getfiltertransaction();return check(item);}function check(tx){if (tx.vout.length<1)return "At least one output required";}'```

2. Run ```listpermissions admin``` and copy the address displayed.

3. Check if the filter exist by listing the transaction filters via:<br />
```listtxfilters```

4. Approving it for deployment using admin address:<br />
```approvefrom [admin-address] [filter-name] true``` (Note if a filter needs to be disabled, run this command but replacing "true" with "false").

To deploy stream filters using multichain-cli;

1. Create a stream filter by entering the command:<br />
```create streamfilter [filter-name] '{}' '[javascriptcode]'```

2. Run ```listpermissions admin``` and copy the address displayed.

3. Check if the filter exist by listing the stream filters via:<br />
```liststreamfilters```

4. Approving it for deployment using admin address:<br />
```approvefrom [admin-address] [filter-name] '{"for":"[stream-name]","approve":true}'``` (Note if a filter needs to be disabled, run this command but replacing "true" with "false").