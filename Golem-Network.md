# Golem Network

Golem is using TCP/IP. For making and keeping connections it uses [twisted.internet](http://twistedmatrix.com/documents/current/api/twisted.internet.html). 

## Protocols

### Basic messages (shared between P2P, Task and Resource):

* `MessageHello`

* `MessagePing`

* `MessagePong`

* `MessageDisconnect`

* `MessageRandVal`

* `MessageChallengeSolution`


***


### P2P network specific messages

P2P messages:

* `MessageGetPeers`

* `MessagePeers`

* `MessageFindNode`

Task messages:

* `MessageGetTasks`

* `MessageTasks`

* `MessageRemoveTask`

Nat traversal messages (for task session):

* `MessageWantToStartTaskSession`

* `MessageSetTaskSession`

* `MessageNatHole`

* `MessageNatTraverseFailure`

* `MessageInformAboutNatTraverseFailure`

* `MessageNatTraverseFailure`

* `MessageInformAboutNatTraverseFailure`

Resource messages:

* `MessageGetResourcePeers`

* `MessageResourcePeers` 

Reputation messages:

* `MessageDegree`

* `MessageGossip`

* `MessageStopGossip`

* `MessageLocRank`


***

### Task network specific messages 

Task negotiation:

* `MessageWantToComputeTask`
* `MessageCannotAssignTask`
* `MessageTaskToCompute`

Sending task resources:

* `MessageResourceFormat`
* `MessageAcceptResourceFormat`
* `MessagetDeltaParts`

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


* `MessageGetResource`
* `MessageResourc`
* `MessagePushResourc`
* `MessageHasResource`
* `MessageWantResource`
* `MessagePullResource`
* `MessagePullAnswer`
* `MessageSendResource`

***

### Manager network specific messages 

_this is old manager implementation = this messages should not be useful anymore_

* `MessagePeerStatus`
* `MessageKillNode`
* `MessageKillAllNodes`
* `MessageNewTask`
* `MessageNewNodes`