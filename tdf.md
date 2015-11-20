# Golem Task

Golem task should be an implementation of a class `Task` (from golem/task/task_base.py). It contains `TaskHeader` and a source code that will be executed. 

`TaskHeader` contains a "task offer", other nodes share this information between themselves and decide whether they want to compute it based on this data. `TaskHeader` should contain:
* information that is sufficient to contact requesting node (address and port or id)
* information about task and subtask timeouts
* information about expected caps (estimated memory, resource size)
* information about environment

`ComputeTaskDef` contains information that is forwarded to `TaskComputer` and used to execute code. 

`TaskBuilder` is a helper class for building `Task`. It must implement function build that returns a new Task instance. 

# Golem Renderer Task

Rendering Tasks should implement a few additional methods that will be connected with graphical interface. 