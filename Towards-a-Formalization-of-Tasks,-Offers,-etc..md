# Towards a Formalization of Tasks, Offers etc.


## Task Description

Task description is the set of parameters characterizing a computation task from the point of view of task requester. Not all of those parameters are relevant for the providers, for example the requester does not to have to announce the deadline for the whole task to collect the offers (but it will be taken into account when selecting offers).

**Task description** `t = (W, T, C)`, where:
* `W` (the **workload**?, **size**?) is the estimated amount of work required to complete the task, in hours of work of the standard computer; `W` may be a vector with components `W_cpu`, `W_gpu`, `W_mem`, `W_band`, for example a task that requires a lot of memory but is not very computation-intensive could have `W_mem = 3h` and `W_cpu = 1h`.
* `T` is the **deadline**, ie a time at which the task should be completed.
* `C` is the **budget**, ie max total price for the task.

It is reasonable to expect that either `T < T_loc` or `C < C_loc`, where `T_loc` and `C_loc` is the estimated time and cost of computing the task by the requester, respectively.

Besides `W`, `T` and `C` we may consider other possible parameters of a task description:
* `N` -- the max number of subtasks (with more or less equal workload) to which the task may be divided, or alternatively, the workload `w` of a smallest subtask computable by a provider (this is equivalent since `w = W/N`).
* `R` -- the size of resources (eg in Mbytes). But `R` may be also encoded as a component(s) of `W` (or omitted altogether).
* `Q` -- information on the capabilities required for completing the task, for example that the task requires Blender ver. 2.7. Some such requirements can perhaps be encoded in `W`?

Anything else?


## Task Announcement

Task announcement is performed by the requester to inform the providers of the availability of a new task. The providers should respond with offers. The announcement should contain any data that can be used to filter out offers that are not applicable, for example from a provider that cannot complete even a single subtask within the specified deadline or which lacks required software.


## Offers

Provider respond to task announcements with offers. There is also a possibility that the requester acquires some  number of offers from some kind of a register or receives them even when no tasks are announced.

**Offer** `o = (I, P, u, U)`, where
* `I` is the **performance index** of the provider. `I` may be a vector with components corresponding to those of `W` in the task description. The meaning of `I` is that it is the measure of the guaranteed performance that the provider, relative to the performance of the standard computer.
* `P` is the **price** for an hour of work of the provider machine.
* `u` and `U` are the min and max **amount of work** the provider is willing to accept.

We may also consider adding an **expiration time** to an offer, or maybe even a **start time** in the future at which the offer becomes valid.

Anything else?


## Reputation

Requester and provider reputation should enter the picture somehow...
