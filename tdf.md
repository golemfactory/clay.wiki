# Golem Task

Golem task should be an implementation of a class `Task` (from golem/task/task_base.py). It contains `TaskHeader` and a source code that will be executed. 

`TaskHeader` contains a "task offer", other nodes share this information between themselves and decide whether they want to compute it based on this data. `TaskHeader` should contain:
* information that is sufficient to contact requesting node (address and port or id)
* information about task and subtask timeouts
* information about expected caps (estimated memory, resource size)
* information about environment

`ComputeTaskDef` contains information that is forwarded to `TaskComputer` and used to execute code. 

`TaskBuilder` is a helper class for building `Task`. It must implement function build that returns a new Task instance. 

`Task` class has task method `build_task(cls, task_builder)` that return new task instance created with a given `TaskBuilder`.

1. `build_task`

All `Task` methods should be called by `TaskManager`. `Task` instance should implement methods:

1.  `initialize(self)`

     Called after adding a new task, may initialize or create some resources or do other required operations. In Blender render task it usually doesn't have to do anything. 

2. `query_extra_data(self, perf_index, num_cores=1, client_id=None)`

    Called when a node asks with given parameters asks for a new subtask to compute. It should   return a `ComputeTaskDef` if a new subtask was assigned or None otherwise. 

3. `short_extra_data_repr(self, perf_index)`

    Should return a short string with general task description that may be used for logging or stats gathering. 

4. `needs_computation`

    Return True if there are still some subtasks that may be dispended, ie. there are subtasks that were never dispended or subtasks that don't pass verification and must be computed again (todo: tasks that has not been computed by sufficient number of nodes). 

5. `computation_started`




6. `computation_finished`

7. `computation_failed`

8. `verify_subtask`

9. `get_total_tasks`

10. `get_total_chunks`

11. `get_active_chunks`

12. `get_chunks_left`

13. `get_progress`

14. `accept_results_delay`

15. `prepare_resource_delta`

16. `test_task`

17. `update_task_state`

18. `get_price_mod`

    Return price modifier for given subtask. This number may be taken into account during 
19. `get_trust_mod(self, subtask_id)`

    Return trust modifier for given subtask. This number may be taken into account during increasing or decreasing trust for given node after successful or failed computation. 

# Golem Renderer Task

Rendering Tasks should implement a few additional methods that will be connected with graphical interface. 

1. `query_extra_data_for_test_task`

   This function is called by `TaskTester`, it should return `ComputeTaskDef` for very small and quick subtask that will be used to check definition correctness. 

