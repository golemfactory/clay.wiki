# Golem Network

Golem is using TCP/IP. For making and keeping connections it uses [twisted.internet](http://twistedmatrix.com/documents/current/api/twisted.internet.html). 

To connect with the network seed address and port is required. Seed data are placed in app_cfg.ini configuration file and can be changed by editing this file or by editing properties in Golem GUI. 

Network topology should be based on Kademlia-like protocol (there is a beginning but it should be modified and optimized to be more like RLPx or Coral).

## Protocols

### Basic messages (shared between P2P, Task and Resource):

* `MessageHello` - introduction message sends at the beginning of each session. 
* `MessagePing` - ping other node (to check if it's still active).
* `MessagePong` - answer to pong.
* `MessageDisconnect` - ask for disconnection and give a reason.
* `MessageRandVal` - send back signed random value that was added to hello message.
* `MessageChallengeSolution` - send back signed solution to challenge that was added to hello message. 


***


### P2P network specific messages

P2P messages:

* `MessageGetPeers` - ask for known peers.
* `MessagePeers` - send information about other peers.
* `MessageFindNode` - ask about peers that are close to given id.

Task messages:

* `MessageGetTasks` - ask for known tasks. 
* `MessageTasks` - send task headers. 
* `MessageRemoveTask` - remove task from known task headers.

Nat traversal messages (for task session):

* `MessageWantToStartTaskSession`
* `MessageSetTaskSession`
* `MessageNatHole`
* `MessageNatTraverseFailure`
* `MessageInformAboutNatTraverseFailure`
* `MessageNatTraverseFailure`
* `MessageInformAboutNatTraverseFailure`

Resource messages:

* `MessageGetResourcePeers` - ask about known resource network nodes. 
* `MessageResourcePeers`  - send list of known resource network nodes. 

Reputation messages:

* `MessageDegree` - send node degree in p2p network (useful for differential gossip protocol).
* `MessageGossip` - send gossip vector to chosen nodes. 
* `MessageStopGossip` - inform other nodes that gossip vector has converged. 
* `MessageLocRank` - send local rank change to neighbours (after changing your local rank). 


***

### Task network specific messages 

Task negotiation:

* `MessageWantToComputeTask` - volunteer to compute task. 
* `MessageCannotAssignTask` - refuse to assign task to this node.
* `MessageTaskToCompute` - send `ComputeTaskDef` to node when he was chosen for computation. 

Sending task resources:

* `MessageGetResource` - ask requesting node for resources to assigned task. 
* `MessageResourceFormat` - send information about resource format (sending files with producer or zipped file in one message). 
* `MessageAcceptResourceFormat` - accept proposed resource format and allow requester nodes to start sending. 
* `MessageResource` - old method for sending resource through task network. 
* `MessagetDeltaParts` - new method for sending information about resources that need to be collected through resource network. 

Returning results:

* `MessageReportComputedTask`
* `MessageGetTaskResult`
* `MessageTaskResult`
* `MessageTaskFailure`
* `MessageSubtaskResultAccepted`
* `MessageSubtaskResultRejected`

Nat traversal messages:

* `MessageStartSessionResponse`
* `MessageNatPunch`
* `MessageWaitForNatTraverse`
* `MessageNatPunchFailure`
* `MessageMiddleman`
* `MessageJoinMiddlemanConn`
* `MessageBeingMiddlemanAccepted`
* `MessageMiddlemanAccepted`
* `MessageMiddlemanReady`

***


### Resource network specific messages



* `MessagePushResource`
* `MessageHasResource`
* `MessageWantResource`
* `MessagePullResource`
* `MessagePullAnswer`
* `MessageSendResource`

***

### Manager network specific messages 

_this is old manager implementation = this messages should not be useful and they probably don't work anymore_

* `MessagePeerStatus` - send peer state snapshot to Golem manager. 
* `MessageKillNode` - ask node to kill himself. 
* `MessageKillAllNodes` - ask node to kill himself and all other nodes on this machine. 
* `MessageNewTask` - ask node to add an example task to the network
* `MessageNewNodes` - ask node to start other nodes on his machine. 