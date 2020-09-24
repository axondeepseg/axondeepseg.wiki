## Commit message
```
BUG:   - a change made to fix a runtime issue (crash, segmentation fault, exception, incorrect result)
OPT:   - a performance improvement, optimization, enhancement
BIN:   - binaries
NEW:   - new functionality added to the project (e.g., new function)
REF:   - refactoring (edits that don't impact the execution)
DOC:   - changes not related to the code (comments, documentation, removing/renaming file, ...).
TEST:  - for adding or changing tests
DEV:   - related to development (under /dev folder)
INST:  - a modification in the installation/package creation of the toolbox
```
## Issue category

* `bug` if the change fixes a error in the code.
* `feature` if the change introduces a new functionality to AxonDeepSeg.
* `enhancement` if the change expands an existing functionality or refactoring.
* `documentation` if the change is documentation related to AxonDeepSeg.
* `testing` if the change is test related to AxonDeepSeg.
* `installation` if the change alters the installation of AxonDeepSeg.

## Issue priority

* `priority:LOW`.
* `priority:MEDIUM`.
* `priority:HIGH`.

## Branch and Pull requests

* NEVER solve an issue directly on Master. Instead, open a Branch. Prefix the branch name with a personal identifier and a forward slash; If the branch you're working on is in response to an issue, provide the issue number;
Add some text that makes the branch name meaningful.
* Examples:
  * `maf88/fix-lossy-int8-conversion`
  * `jca/1234-rewrite-segment_axon`
* Solve the issue on your branch. Do regular merge from master to always be up-to-date.
* When finished, do a Pull request.
* The issue will be automatically closed once the PR is merged with master.

