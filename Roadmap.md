# Golem Milestones

## [Brass Golem](https://github.com/imapp-pl/golem/milestones/Brass%200.3) 
> ...these are created to fulfill one goal, set at the time of their creation, and wait with absolute patience until activated to perform this task.

Brass Golem is where we are at the moment. The current version of Golem is focused only on rendering in Blender and although it will be useful to CGI artists, we consider CGI rendering to be primarily proof of concept and training ground. Brass Golem, after full cycle of test will be released in Autumn this year and although we do not expect blender CGI rendering alone to create enough turnover to justify all the work we have put in the project, still this will be the first decentralised computing power market and at the same time (most likely) the first thing you will be able to pay for with your Ethers (other than The DAO tokens). 

Next versions: 
 * [0.3] (https://github.com/imapp-pl/golem/milestones/Brass%200.3) 
 * [0.4] (https://github.com/imapp-pl/golem/milestones/Brass%200.4) 

## [Clay Golem](https://github.com/imapp-pl/golem/milestones/Clay%20)
> There is a chance (...) that a Clay Golem will be possessed by a chaotic evil spirit. If this happens control is lost and the Golem attacks the closest living creature.

Clay Golem is meant to be a big leap from where we are at the moment and that will come at costs of not necessarily full stability and security. So although some of the features of the Clay Golem (especially improved nat-punching and new use cases) will probably make it to release phase, Clay Golem as defined at milestone 1 will remain a laboratory creature, serving as a bridge between Brass and Stone phase. 

Most important changes: improved protocols, more computing environments (VM, host-direct). 

## [Stone Golem](https://github.com/imapp-pl/golem/milestones/Stone%20)
> Stone Golems do not revoke their creators control like (...) Clay Golems.

Stone Golem will be the first version close to what we meant Golem to be. Apart from increased security and stability, the most important improvement will be introduction of basic task API and task deployment framework: we do not want to develop use case by use case by ourselves, but our objective is to give the developers means to integrate with Golem. This will also be supplemented with the transaction system features allowing for payments for software use - along with the payments for the use of hardware. 

Most important changes: basic Task API, basic SaaS support

## [Iron Golem](https://github.com/imapp-pl/golem/milestones/Iron)
> Iron Golems are made of iron and are among the strongest type of Golem. They never revoke the control of the wizard that created them.

Compared to Stone Golem, it will have much more and advanced task API and task definition framework (with task definition UI/GUI). We also plan integrations with other projects within the Ethereum space, like on-chain reputation systems or extensions of transaction system enhancing it capacity and functionality (at the moment Raiden seems to be a good fit for that). 

Most important changes: Task API, SaaS support


***


| Version | Brass Golem                  | Clay Golem                         | Stone Golem           | Iron Golem |
|---------|------------------------------|------------------------------------|-----------------------|------------|
| Delivery | Now | 28 II 2017 | 31 IV 2017 | 31 I 2018 |
| Milestone | Start of the project  | Milestone 1 | Milestone 2 | Milestone 3 |
| Purpose | Blender rendering | General rendering, <br> crypto mining, <br> scientific & <br> engineering use cases | Basic task API<br> Basic task definition framework | Task API<br> Task defintion framework |
| Asset sharing & management | IPFS | IPFS <br> Public data link | IPFS <br> Public data link | IPFS <br> Public data link |
| Computing environment | Docker container | Docker container <br> Virtual Machine <br> Host-direct mode | Docker container <br> Virtual Machine <br> Host-direct mode <br> Environment distribution system | Docker container <br> Virtual Machine <br> Host-direct mode <br> Environment distribution system |
| Reputation system | Basic gossip protocol <br> Local verification | Gossip protocol <br> + reduntant verification | + software creator reputation <br> + whitelist and blacklist | + Potential integration <br> with Ethereum reputation system  |
| Client | Integrated, basic GUI |Integrated, basic GUI <br> console | + advance GUI | + task definition UI/GUI |
| Network | ÐΞVp2p inspired protocol | significant nat-punching improvement | (basic ALEX's p2p) | (advance ALEX's p2p) |
| Transaction system  | Integrated Ethereum-based | + lottery contract  | + basic SaaS support | + advanced SaaS support <br> + Potential Raiden integration |

    



