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

* Create a new branch locally (from master) and give it a [relevant name](https://github.com/neuropoly/axondeepseg/wiki/Rules-for-commits-and-issues-labelling-(git)#branch-and-pull-requests) (make sure you have the last updated version of master before creating a new branch from it):
```
git branch name_of_your_branch
git checkout name_of_your_branch
```
* Implement/add the new feature on that branch and push remotely when you finish development:
```
git push origin name_of_your_branch
```
* Go to GitHub and **create a new PR** by selecting the new branch (name_of_your_branch -> master).
* The **title of the PR** should be short (50 chars or less), should explicitly summarize the purpose of the PR, and should not include the issue number (do it in the PR description instead). See PR example [here](https://github.com/neuropoly/axondeepseg/pull/93).
* **Describe** the added feature: ff the PR fixes some issues, please write it as follows: "Fixes #XXXX, Fixes #YYYY, Fixes ZZZZ". That syntax will automatically close the related issues upon merging. See PR example [here](https://github.com/neuropoly/axondeepseg/pull/93).
* Please add one (only one) [category label](https://github.com/neuropoly/axondeepseg/labels?utf8=%E2%9C%93&q=category) that best describe the proposed changes. You can also add other labels to help us assign reviewers.
* **Request reviewers** (at least one needs to review and accept) and **submit the PR**.
* When at least one reviewer accepts the PR AND the Travis Continuous Integration system succeeds, you will be able to **merge to master** and delete the development branch.