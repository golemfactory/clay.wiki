# IOTA - Decentralized Internet of Things Token

* [Official site](http://www.iotatoken.com/)
* [Tangled whitepaper](http://188.138.57.93/tangle.pdf)

IOTA is decentralized cryptocurrencie build on to of Tangled (directed acyclic graph) instead of blockchain. 
It cain communicate with blockchains like Bitcoin or Ethereum and be an oracle for those blockchains. 

New transaction in Tangled must be approve two previous transactions. Approvals are represented as directed edges in tangled graph (transacations are vertices). If there is a path from A to B with the length of two transactions, then A indirectly approves B. 

Transactions have weights that are in 3^n and represents the amount of work that issueing node invested into it. 
* Cumulative weight of a transaction is a sum of a transaction weight and sum of all directly and inderectly approving transactions weights. 
* Score - sum of a transaction weight and sum of all directly and inderectly approved transactions weights. 

Users accepts results of transaction with high enough cumulative weight. Cumulative weight should grow in linear time. 

In the whitepaper it is said that double-spending attack that is based on big double-spending transactions (second transaction has huge weight) will always succeed. Therefore they need weight limits in the system. Then system will allow to succeed double-spending transaction with a low probability, but only if computing power of the attacker is lower then overall transaction arrival rate mulitplied by mean weight of generic transaction. Therefore system will be only safed if it will be actively used by many users. Taking into account that there is no mining and no rewards for keeping tangle working it may be problematic. 


***

IOTA proposed solution based on mulitsignature. Requesting user will make one payment for a multisig account that is controlled by all computing user. Computing user will decide between themselves how to divide profits. Probably 2/3 of users must sign payout transaction. Transaction should be free. 