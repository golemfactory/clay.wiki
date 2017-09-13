# FAQ for developers
## How do I run the linters locally
Get `lint.sh` from here: https://github.com/marmistrz/lintdiff (the version from golemfactory/golem may be older and missing bugfixes)

Then do
```
./lint.sh <reference-branch>
```
If you want to disable some linters, just comment out the relevant entries in the `commands` and `names` arrays.

Report all bugs here: https://github.com/marmistrz/lintdiff