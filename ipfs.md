# IPFS

"The InterPlanetary File System (IPFS) is a new hypermedia distribution protocol, addressed by content and identities" [http://ipfs.io]. In Golem IPFS may be used primarily as a data transfer protocol, for sending task input data and results. 

## Overview of task data transfer using IPFS:

1. Task requester creates the following data files for each subtask:
 * a script file `script.py` to be executed at the compute node's VM, 
 * a configuration `subtask.conf` file to be read by the script,
 * a data file `task.data` shared by all subtasks,
 * a data file `subtask.data` specific to the particular subtask.

2. Task requester adds data files for each subtask to its IPFS repository and pins them
(so that they will not get garbage-collected).

3. Taks requester creates a directory object for each subtask, with the links for 
each data file added in step 2 (`scipt`, `config`, `task-data`, `subtask-data`).

4. Task requester sends the hash (address) of the directory object to the compute node using
some Golem messaging protocol (not IPFS).

5. Compute nodes retrieve the task data from their IPFS repositories using the received hash.

6. After a subtask is computed, the compute node adds the result file to its IPFS repository, pinned,
and sends the hash of the result file back to the requester node.

7. The requester node collects all subtask results, unpins the directory object for the task, so that
the task data will be eventually deleted.

8. Optionally: the requester informs all compute nodes that they may unpin subtask results.


## IPFS implementation

IPFS client is implemented in Go (but Go is not required to use it). Linux and Windows binaries can be downloaded from https://gobuilder.me/github.com/ipfs/go-ipfs/cmd/ipfs. 

IPFS client runs as a daemon and can be controlled using a command-line interface or via a HTTP API exposed on port 5001 (default port number, configurable). 

Example command line for getting contents of an object identified by `QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe` (`base58` encoding of the object's multihash):
```
$ ipfs object get /ipfs/QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe
{
  "Links": [
    {
      "Name": "about",
      "Hash": "QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V",
      "Size": 1688
    },
    {
      "Name": "contact",
      "Hash": "QmYCvbfNbCwFR45HiNP45rwJgvatpiW38D961L5qAhUM5Y",
      "Size": 200
    },
    {
      "Name": "help",
      "Hash": "QmY5heUM5qgRubMDD1og9fhCPA6QdkMp3QCwd4s7gJsyE7",
      "Size": 322
    },
    {
      "Name": "quick-start",
      "Hash": "QmUzLxaXnM8RYCPEqLDX5foToi5aNZHqfYr285w2BKhkft",
      "Size": 1697
    },
    {
      "Name": "readme",
      "Hash": "QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB",
      "Size": 1102
    },
    {
      "Name": "security-notes",
      "Hash": "QmTumTjvcYCAvRRwQ8sDRxh8ezmrcr88YFU7iYNroGGTBZ",
      "Size": 1027
    }
  ],
  "Data": "\u0008\u0001"
}
```
The same command via HTTP API:
```
$ curl "http://127.0.0.1:5001/api/v0/object/get?arg=QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe&encoding=json"
{
  "Links": [
    {
      "Name": "about",
      "Hash": "QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V",
      "Size": 1688
    },
[...]
```

### Python API

There is a python module that uses the HTTP API: https://github.com/ipfs/python-ipfs-api
Example use:
```
>>> import ipfsApi
>>> api = ipfsApi.Client('127.0.0.1', 5001)
>>> obj = api.object_get('QmVtU7ths96fMgZ8YSZAbKghyieq7AjxNdcqyVzxTt3qVe')
>>> obj
{u'Data': u'\x08\x01', u'Links': [{u'Hash': u'QmZTR5bcpQD7cFgTorqxZDYaew1Wqgfbd2ud9QqGPAkK2V', u'Name': u'about', u'Size': 1688}, {u'Hash': u'QmYCvbfNbCwFR45HiNP45rwJgvatpiW38D961L5qAhUM5Y', u'Name': u'contact', u'Size': 200}, {u'Hash': u'QmY5heUM5qgRubMDD1og9fhCPA6QdkMp3QCwd4s7gJsyE7', u'Name': u'help', u'Size': 322}, {u'Hash': u'QmUzLxaXnM8RYCPEqLDX5foToi5aNZHqfYr285w2BKhkft', u'Name': u'quick-start', u'Size': 1697}, {u'Hash': u'QmPZ9gcCEpqKTo6aq61g2nXGUhM4iCL3ewB6LDXZCtioEB', u'Name': u'readme', u'Size': 1102}, {u'Hash': u'QmTumTjvcYCAvRRwQ8sDRxh8ezmrcr88YFU7iYNroGGTBZ', u'Name': u'security-notes', u'Size': 1027}]}
```


## References

* IPFS paper: https://ipfs.io/ipfs/QmR7GSQM93Cx5eAg6a6yRzNde1FQv7uL6X1o4k7zrJa3LX/ipfs.draft3.pdf
* API Reference: https://ipfs.io/docs/api/
* Command Reference: https://ipfs.io/docs/commands/







