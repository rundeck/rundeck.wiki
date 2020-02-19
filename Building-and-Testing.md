There are several top-level targets for a full Rundeck build, but there are also ways to only build the lower-level components during development or testing.

Requirements:

* Java 8.  Make sure `JAVA_HOME` is set.
* GNU Make (for docs and packaging: rpm,deb)
* [Gradle](http://gradle.org) (can use gradlew wrapper script without installing gradle beforehand)
* Docker (for test suite)

Rundeck is composed of these components:

* java libraries.  Build system: [gradle](http://gradle.org)
    * core - located in `core/`
    * rundeck-storage/* - located in `rundeck-storage/`
* plugins - located in `plugins/`. Build system: [gradle](http://gradle.org)
* rundeckapp - located in `rundeckapp/`. Build system: [grails](http://grails.org). (Depends on *core libs*,*plugins*)
* docs - located in `docs/`. Build system: GNU Make, [pandoc](http://johnmacfarlane.net/pandoc/). *optional*
* rundeck-laucher - located in `rundeck-launcher/`. Build system: gradle

Gradle based build components already include the "gradle wrapper" so they do not require a local gradle installation.  You can use the `gradlew` or `gradlew.bat` scripts that are included.

Gradle and grails can be used to build the entire project, except for the docs.

Grails uses version 3.3.8  

The top-level build system is GNU Make or gradle.  The Makefile separately invokes gradle to build the subcomponents as well as the docs. 

Performing a Full Build
---------

To build the rundeck-launcher:

    ./gradlew build

To build the rpm (depends on full gradle build)

    cd packaging && make rpm

To build the .deb  (depends on full gradle build)

    cd packaging && make deb

Building using an HTTP proxy
----

Building Rundeck requires access to the internet, but it is possible to use an HTTP proxy instead of direct internet access.

* Requires: UNIX or Linux system, bash, GNU make, wget, Java 7/8
* no git required

In a nutshell, set the `http_proxy` and `https_proxy` environment variables appropriately, then download a tarball from github (which sidesteps the need to use a proxy for git), then build.

In more detail:

    # Download and unpack the tarball. Replace Proxy URLs appropriately.
    # You can also use a tarball from a different revision or tag.
    http_proxy=http://172.16.123.1:80 https_proxy=http://172.16.123.1:80 wget https://github.com/rundeck/rundeck/tarball/v1.3 -O - | tar xvz
    # NOTE: on CentOS 5 add --no-check-certificate because github's CA is not in the
    # (quite old) root cert set in CentOS 5. Or, update the root certs.
    http_proxy=http://172.16.123.1:80 https_proxy=http://172.16.123.1:80 wget --no-check-certificate https://github.com/rundeck/rundeck/tarball/v1.3 -O - | tar xvz

    # At this point there should be a directory called: rundeck-rundeck-<git revision>
    cd rundeck-rundeck-*

    # Run the build
    # On Debian or Ubuntu:
    JAVA_HOME=/usr/lib/jvm/java-7-openjdk http_proxy=http://172.16.123.1:80 ./gradlew clean build
    # OR: On CentOS:
    JAVA_HOME=/usr/lib/jvm/java-1.7.0 http_proxy=http://172.16.123.1:80 ./gradlew clean build

    # After build completes, copy the launcher into a working directory and start it
    mkdir ~/rundeck
    cp rundeck-launcher/launcher/build/libs/rundeck-launcher-X.Y.0.jar ~/rundeck
    cd ~/rundeck
    java -jar rundeck-launcher-X.Y.0.jar

Component builds
----

* core : use gradle directly: `./gradlew -p core clean build`
* plugins: use gradle: `./gradlew -p plugins`. (Depends on *core*)
* rundeckapp: use gradle, or use grails directly. 
    * gradle: `./gradlew -p rundeckapp build` (this internally downloads and uses grails)
    * grails: Set your `GRAILS_HOME` env variable to a Grails 2.4.4 installation.  Then perform: `cd rundeckapp; grails prod war`.  (Depends on *core*,*plugins*)
* rundeck-launcher: use gradle. `./gradlew -p rundeck-launcher clean build`  (Depends on *core*,*plugins*,*rundeckapp*)


Building Documentation
----

Documentation requires [pandoc](http://johnmacfarlane.net/pandoc/) to build. This is only required for the `rpm/deb` targets. Set your PATH to include the location of pandoc. e.g. `export PATH=$PATH:$HOME/.cabal/bin`. Then use GNU Make:

    cd docs; make

Testing
------

To perform tests on the components:

* core: use gradle check: `./gradlew -p core check`
    * to test a single test class, use `./gradlew -Dtest.single=classname test`
* rundeckapp: 
    * with gradle: `./gradlew -p rundeckapp check`
    * grails directly: `cd rundeckapp; grails test-app`
        * to test a single unit or integration test such as "MyDomainTests", use: `grails test-app MyDomain :unit` or `grails test-app MyDomain :integration`.

Verify Artifacts
------

Verify that the built artifacts contain all of the expected components by using the `testbuild.groovy` script:

    groovy testbuild.groovy -gradle -debug

The `-debug` is optional, and will print all verification info. Otherwise only failures will be printed.  The exit code will indicate success `0` or failure (non-zero).

API Testing
------

The Rundeck CLI tools and HTTP API can be tested against a running Rundeck server instance.

Requirements: curl, [xmlstarlet](xmlstar.sourceforge.net/) and [jq](http://stedolan.github.io/jq/) (on mac os x, these can both be easily installed with [homebrew](http://brew.sh/))

If you have previously performed the full build of the launcher, a script named `run-api-tests.sh` 
can be used to run the launcher in a test mode, and execute all of the api test scripts:

    ./gradlew clean build && bash run-api-tests.sh

To run the API test scripts manually against an already-running Rundeck installation:

    export RDECK_BASE=/path/to/rdeck/base
    export PATH=$PATH:$RDECK_BASE/tools/bin # if using launcher
    bash test/test.sh [http://server:port] [username] [password]

This test assumes the server is running at `http://localhost:4440` if not specified, and the default `admin:admin` username and password if they are not specified.  It will create a `test` project and perform tests of the API endpoints.

If you wish to add a new API endpoint test, see the examples under `test/api/test-*.sh`.

## Specifying a single API Test

As done in the `run-api-tests.sh` script, export an environment variable `TEST_NAME` with the name of
a single api test file to run:

    TEST_NAME=test-job-run.sh bash test/test.sh http://myhost:4440 admin admin