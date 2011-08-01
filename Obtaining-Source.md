There are two ways to obtain the source code to RunDeck.

## Using git

Follow the instructions at http://help.github.com/ to clone the source. The git repository URL is available from the "Source" button above.

### Setting up git for github on CentOS 5

git is not in the main repositories on CentOS 5, but can be obtained from [EPEL](https://fedoraproject.org/wiki/EPEL).

In addition, the CA bundle must be updated for git to be able to connect to github. Follow the [instructions here](http://eric.lubow.org/2011/security/fixing-centos-root-certificate-authority-issues/).

* In a nutshell: backup `/etc/pki/tls/certs/ca-bundle.crt` and replace it with [Mozilla's bundle](http://curl.haxx.se/docs/caextract.html).

## Downloading a source distribution

The source can be downloaded from [RunDeck's download page](http://rundeck.org/downloads.html).

