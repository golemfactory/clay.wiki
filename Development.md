# FAQ for developers
## How do I run the linters locally?
Get `lint.sh` from here: https://github.com/marmistrz/lintdiff (the version from golemfactory/golem may be older and missing bugfixes)

Then do
```
./lint.sh <reference-branch>
```
If you want to disable some linters, just comment out the relevant entries in the `commands` and `names` arrays.

Report all bugs here: https://github.com/marmistrz/lintdiff

## How do I add an RPC call?
1. choose a target function in `golem.client.Client`, say: `foo`
2. give a name for it in `golem.rpc.mapping.aliases`. This can be anything
3. create a property in `golem.rpc.mapping.core.CORE_METHOD_MAP`, which matches the name of the functions, so here: `foo`.