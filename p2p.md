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

### P2P specific messages

P2P messages:

* `MessageGetPeers`

* `MessagePeers`

* `MessageFindNode`

Task messages:

* `MessageGetTasks`

* `MessageTasks`

* `MessageRemoveTask`

Task nat-punching messages:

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

* `MessageLocRank