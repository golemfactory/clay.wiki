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









