### Branching model in Alice Lab

**Master Branch**
- Never code on master
- Always is release-ready (anyone can clone/download and it works)
- only merge develop into master when the team agrees (suggest always opening a github issue to resolve this)

**Develop Branch**
- Never code on *develop*
- Should always build & work
- feature branches fork from here (i.e. on branch 'develop' do:
```shell 
git checkout -b nameOfNewBranch
```
then develop on that branch and merge *only* working changes into the *develop branch*

**Feature Branches**
- try to limit scope to smaller change(s)
To create one:
```shell
# always create feature branch from the develop branch (never from master)
# so on branch 'develop'
git checkout -b nameOfNewBranch
# now set github.com to track this branch (so others can access it too)
git push -u origin nameOfNewBranch
```
**Branching Workflow:**
- Always make changes on a _feature_ branch, only
- when ready to move changes to _develop_ branch:
1. merge _develop_ into _feature_ 
```shell
git merge develop feature
```
2. resolve any new conflicts, commit
3. switch to develop
```shell
git checkout develop
```
4. merge _feature_ into _develop_
```shell
git merge feature develop
```
 
