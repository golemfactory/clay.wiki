# Golem Milestones

## [Brass Golem](https://github.com/imapp-pl/golem/milestones/Brass%20Golem) 
> these are created to fulfill one goal 

It will be Golem Render that will allow users to render picture with Blender and LuxRender. Comutation will take place inside Docker containers, resources will be transfered with IPFS. There will be also experimental payment system integrated with Ethereum.

## **Flesh Golem**
> the weakest of all golems and may go berserk

Multipurpose Golem with various use cases from different domains (rendering, computational chemistry, machine learning, business). Computation may take place on Virtual Machine. Reputation and auction system will be improved. 
There will be also improved GUI, fully functional console interface (interactive?).  

## **Clay Golem**
> likely representative of tranditional golems

This version will be the first universal solution. There will be full task api specifiaction and task defintion framework that will allow users to define their own tasks. This version should also addadditional verication methods.  

## **Stone Golem**
> twice as strong as Flesh Golems and do not revoke their creators

This version will be even more useful for requesteros thanks to the golem standard library and programming language support.It will also contain map-reduce like algorithm for sorting tasks. 

## **Iron Golem**
> Its features are much smoother than those of a stone golem.

SaaS ready version of Golem with a set of plugins, optimized and deeply tested. There may be also brower interface for requester. 


| Version     | Requester                    | Provider                           | SaaS                  |
|-------------|------------------------------|------------------------------------|-----------------------|
| Brass       | Blender, Ethereum, IPFS      | docker, basic auction & reputation |                       |
| Flesh       | various use cases, GUI       | VM, reputation, console UI         |                       |
| Clay        | Task API, TDF, verification  | lottery contracts (?)              |                       |
| Stone       | GSTD, topological sorting    |                                    |                       |
| Iron        |                              |                                    | support and contracts |
    

Open questions:
* network abstraction layer 
   - potential nat-punching improvement?
   - upnp support (is it really worth it?)
   - network adapters (for http, fpt, etc) do we still want them?
* communication protocols
   - are we still palnning to use Ethereum p2p protocols? (when?) 
* virtual machine
   - on windows docker is already in virtual machine - we shouldn't care
   - should we care on Linux? how safe are dockers?
   - are we going to allow to use computation environments with windows (on virtual machine)? how may it work?
* saas
   - any ideas how to do it? computational users should own the software and put it in specific directory? binaries with ttl? 
   - how saas contract may look like?
* task definition framework
   - just a template? are we going to use an interface?


# Golem Renderer 

1. P2P Network
   1. Integration test framework (on Core); **December 23, 2015**.
   2. NAT test scenarios.
   3. Messaging Protocol (makes network topology irrelevant).
2. Running tasks in Docker (on Linux and Windows); **January 31, 2016**.
3. Resource distribution.
   1. IPFS.
   2. Point2Point.
4. Payment System
   1. Payments contracts repository with subaccounts contract (private Ethereum network); **Februrary 15, 2015**.
   2. Golem-Ethereum integration, **February 29, 2015**.
   3. Payments contracts repository with lottery contract (optional); **February 29, 2015**.
   4. Transaction negotiation protocol (simple auction system that may be optimized in the future). **January 31, 2016**. 
5. Design and implement User Interface.
   1. Console interface
   2. Graphical interface for requesting nodes;
   3. Graphical interface for computing nodes
   4. Node monitor
6. Blender.
   1. Integration with Blender (plugin). **May 31, 2016**. 
   2. Examples of Blender rendering tasks. **January 31, 2016**.


# Milestones from grants documentation

1. Public repository of Ethereum contracts for micropayments; **February 29, 2016**.
2. Implementation of Golem peer-to-peer client; **March 31, 2016**. 
3. Integration of Ethereum payments with Golem; **April 30, 2016**. 
4. Blender plugin for Golem; **May 31, 2016**.
5. GUI for managing distributed rendering tasks; **June 30, 2016**.

# Features and tests to add

* [P2P Network](https://github.com/imapp-pl/golem/milestones/P2P%20Network%20Interoperability)
* [Payments system](https://github.com/imapp-pl/golem/milestones/Payment%20system)
* [Blender Environment](https://github.com/imapp-pl/golem/milestones/Blender%20Environment)
* [User interface](https://github.com/imapp-pl/golem/milestones/User%20Interface)
* [Golem Network Renderer](https://github.com/imapp-pl/golem/milestones/Golem%20Worldwide%20Renderer) 