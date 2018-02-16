## Bug reporting template

Please use the following template to submit a bug report in the issues:

* **Title:** *[BUG] Summary of the issue.* ex:"[BUG] fail in apply_model function when using rgb image as input."
* **Environment:** Specify what OS/Ubuntu and axondeepseg version you are using.
* **Step to reproduce:** List all the steps that caused the issue (including code snippets).
* **Bug log:** include the output of the bug obtained.

## Adding a new feature - General guidelines

* Work in a secondary dev branch when implementing the feature.
* Write a test case to test the feature.
* Update the documentation accordingly.
* Cite any papers, packages or code snippets used to implement the feature.
* Create a pull request on the master branch to merge the new feature.
* Each pull request should propose ONLY ONE feature (independent from other features in the code).

## Procedure to submit a pull request (PR) for new dev/features/implementations:

* Create a new branch locally (from master) and give it a relevant name:
```
git branch dev_relevant_name
git checkout dev_relevant_name
```
* Implement/add the new feature on that branch and push remotely when you finish development:
```
git push origin dev_relevant_name
```
* Go to GitHub and create a new PR by selecting the new dev branch (dev_relevant_name -> master).
* Describe the added feature, request reviewers, and submit PR.
* When reviewers accept the PR, merge to master and delete the development branch.
