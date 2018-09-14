Introduced in https://github.com/golemfactory/golem/pull/3199  

StateUpdate is a mechanism for communication between Provider and Requestor during (sub)task execution. On a high level: docker script (on a Provider's side), while running, has an ability to send data to main task class (residing on a Requestor side) and get some data back.

On an implementation level, this diagram shows what is actually happening:
[TODO image]

This data has to have a specific format - it has to be a dictionary deserializable by `StateUpdateData.from_dict()`.
So, the general format is:
```
{
  "info": {
    "task_id": TASK_ID,
    "subtask_id": SUBTASK_ID,
    "state_update_id": "1"
  },
  "data": {
    DATA
  }
}
```
Where `TASK_ID` and `SUBTASK_ID` are respectively task and subtask ids of the process that send the message, and `DATA` is a blob of arbitrary data (encodable in json, that is), and **IMPORTANT NOTE**: all strings have to be encoded in `utf-8`. The value under key "data" will be passed as `data` parameter to `Task.react_to_message`.

The `task_id` and `subtask_id` are stored in `params.py` under `params.task_id` and `params.subtask_id`, respectively. Note that they are encoded in `utf-8`.

Process running in docker has to send this data by RPC call `comp.task.state_update` (this is the only parameter that this call takes).

In some situations (at the moment of writing - in all tasks running in `LocalComputer`), this messaging scheme is not available. Before connecting to RPC server, docker script should check if it is the case. If either:
  - `params.py` does not have a `FLAGS` variable
  - `params.FLAGS` dictionary does not have a `"MESSAGES_AVAILABLE"` key
  - `params.FLAGS["MESSAGES_AVAILABLE"]` is `false`

then messaging is not available and the process should not attempt to use them.

To authenticate in RPC server, docker process needs credentials. These are provided in `params.py` file, as `params.user` and `params.secret`. 

Full example on how this whole process works is provided in the `DummyTask`.