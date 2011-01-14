Information on development process...


Branches
--------

* [master] - latest release branch (1.0)
* [development] - cutting edge development, please branch from here if you wish to submit patches
* [release-1.1] - 1.1 release path - open until final bugs are completed and 1.1 is released. it will be merged to master at that point

Other branches are transient at this time.

Performing releases
--------------

Notes on performing release for version x.y

1. create release-x.y branch from development
2. update version numbers
3. build and test release candidate version
4. merge to master
5. tag release vx.y
6. build from master and release x.y
7. copy generated docs to docs/x.y on rundeck.org site
8. copy distribution files to github downloads