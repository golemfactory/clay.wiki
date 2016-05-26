## Starting application

* `argparse.ArgumentError: argument --log-format: conflicting option string(s): --log-format `
[Solution](https://github.com/imapp-pl/golem/issues/113)

## Errors while testing tasks

* `Error 246/247` return as a result of task test - this usually means that memory limit is too low. To fix it go to provider tab, increase maximum memory limit and click "change". Wait a few minutes and then try again. 
