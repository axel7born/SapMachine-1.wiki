# Repository and Branches

## jdk/jdk and jdk/jdk10
All changes in the mercurial repositories [jdk/jdk](http://hg.openjdk.java.net/jdk/jdk/) and [jdk/jdk10]( http://hg.openjdk.java.net/jdk/jdk/) are imported using the tool [git-hg-again](https://github.com/abourget/git-hg-again).
The branches jdk/jdk and jdk/jdk10 are mirrors of the mercurial repositories. We do not add changes in these branches.

## sapmachine and sapmachine10
We build and deliver the  branches sapmachine and sapmachine10. We merge the OpenJDK mirror branches into these branches on a regular basis. We make changes to these branches to add features and bug fixes that won't make it into OpenJDK, as quick as we need them. 
### Merging of mirror branches
For new build tags (e.g jdk-10+42) in the mirror branches, our CI creates Pull Request to merge the corresponding branch to that tag. The Pull Request automatically triggers test builds on our CI system. In order to merge the PR a contributor of the SapMachine repository has to review the build and test results and have a look at the changes for plausibility. Additionally, possible merge conflicts have to be resolved. After merging the PR, the CI system creates a corresponding sapmachine tag (e.g. sapmachine-10+42-0) and starts the builds for the new tags.
If we urgently need changes from a jdk branch, before there is a new build tag, we can create manually a PR. A test run of the PR will automatically start in this case. 

Changes to sapmachine and sapmachine10 should be done, opening a PR.

For each new tag on the sapmachine branches, we build and test binaries and publish them as new release in the GitHub repository.

### Tests

* Snapshot build and test: We build the head of sapmachine and sapmachine10 branch and run gtests and jtreg tests. The gtests are run as part of the build job. Jtreg tests are run in separate jobs, one job for the test suites *hotspot*, *jdk* and *langtools*. The scope of the test is configurable for each job.

* Release build and test: sapmachine and sapmachine branch are scanned for new tags. With a new tag, a release build and jtreg tests are started, one job for the test suites test suites *hotspot*, *jdk* and *langtools*. The scope of the test is configurable for each job. The build result is published as GitHub release. Additionally, new debian and apline packages are build and deployed and docker images are build and published via https://hub.docker.com/u/sapmachine/.

# Contributing - Step by Step

* Clone the repository and checkout the branch you want to add your changes.

```
    git clone http:\\github.com\SAP\SapMachine
    cd SapMachine
    git checkout sapmachine10
```

* Create a new branch for your development.

```
    git checkout -b my-feature-branch
```

* Make your changes - In case you have a patch file you can apply it:
```
     git apply --verbose --whitespace=fix --reject my-changes.changeset
```
* Check your changed files using `git status`. You might need to stage untracked files using `git add`. Commit your changes with `git commit -a`.

* push your branch to github
```
    git push  git push --set-upstream origin my-feature-branch
```
Visit the repository with your browser. Using the web UI, create a new PR to merge your branch into sapmachine or sapmachine10.
Once the PR is created an automatic test build is started. The PR can be merged if one reviewer approved the change and the test build finished successfully. 









