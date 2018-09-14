Introduced in https://github.com/golemfactory/golem/pull/3199  

StateUpdate is a mechanism for communication between Provider and Requestor during (sub)task execution. On a high level: docker script (on a Provider's side), while running, has an ability to send data to main task class (residing on a Requestor side) and get some data back.

On an implementation level, this diagram shows what is actually happening:
[TODO image]