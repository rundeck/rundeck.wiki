### About

The rundeck docs are stored in the [rundeck-docs](https://github.com/dtolabs/rundeck-docs) repository.

Each version is stored in a branch named "docsX.Y"

### Howto update the rundeck-docs repo with latest docs

clone rundeck-docs repo:

    git clone git@github.com:dtolabs/rundeck-docs.git

Download rundeck-launcher-x.y.jar from [Rundeck Downloads][1]

  [1]:https://github.com/dtolabs/rundeck/downloads

Extract docs and upload new branch:

    cd rundeck-docs
    sh load.sh ../rundeck-launcher-x.y.jar x.y
    git commit -m "Added docs for version x.y"
    git push origin docsx.y

Finally, update the rundeck.org site via github pages: [[Rundeck-site]]