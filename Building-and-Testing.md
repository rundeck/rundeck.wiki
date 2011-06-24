There are several top-level targets for a full RunDeck build, but there are also ways to only build the lower-level components during development or testing.

Requirements:

* Java 5.  Make sure `JAVA_HOME` is set.
* GNU Make

RunDeck is composed of these components:

* core - located in `core/`.  Build system: [gradle](http://gradle.org)
* plugins - located in `plugins/`. Build system: [gradle](http://gradle.org) (Depends on *core*)
* rundeckapp - located in `rundeckapp/`. Build system: [grails](http://grails.org). (Depends on *core*,*plugins*)
* docs - located in `docs/`. Build system: GNU Make, [pandoc](http://johnmacfarlane.net/pandoc/). *optional*

Gradle based build components already include the "gradle wrapper" so they do not require a local gradle installation.  You can use the `gradlew` or `gradlew.bat` scripts that are included.

Grails uses version 1.2.0. 

The `build.sh` script can build `core` and `rundeckapp`, and will download all build dependencies for your (grails & jetty).

The top-level build system is GNU Make combined with a Bash script.

Performing a Full Build
---------

To build the rundeck-launcher:

    make

To build the rpm

    make rpm

To build the .deb

    make deb

Component builds
----

* core : either use the `build.sh` script: `./build.sh rundeck_core`, or use gradle directly: `cd core; ./gradlew clean build`
* plugins: use gradle: `cd plugins; ./gradlew`. (Depends on *core*)
* rundeckapp: either use the `build.sh` script: `./build.sh rundeckapp`, or use grails directly. Set your `GRAILS_HOME` env variable to a Grails 1.2.0 installation.  Then perform: `cd rundeckapp; grails prod build-launcher`.  (Depends on *core*,*plugins*)

Building Documentation
----

Documentation requires [pandoc](http://johnmacfarlane.net/pandoc/) to build. This is only required for the `rpm/deb` targets. Set your PATH to include the location of pandoc. e.g. `export PATH=$PATH:$HOME/.cabal/bin`. Then use GNU Make:

    make clean docs

After that you can build the launcher/rpm/deb and it will include the docs.

Testing
------

To perform tests on the components:

* core: use gradle check: `cd core; ./gradlew check`
    * to test a single test class, use `./gradlew -Dtestcase=classname test:single`
* rundeckapp: use grails test-app: `cd rundeckapp; grails test-app`
    * to test a single unit or integration test such as "MyDomainTests", use: `grails test-app MyDomain :unit` or `grails test-app MyDomain :integration`.

API Testing
------

The RunDeck CLI tools and HTTP API can be tested against a running RunDeck server instance.

    export RDECK_BASE=/path/to/rdeck/base
    sh test/test.sh [http://server:port] [username] [password]

This test assumes the server is running at `http://localhost:4440` if not specified, and the default `admin:admin` username and password if they are not specified.  It will create a `test` project and perform tests of the API endpoints.

If you wish to add a new API endpoint test, see the examples under `test/api/test-*.sh`.