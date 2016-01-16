We use Travis CI to automatically test the compiler and the VM.

**Current status:** [![Build Status](https://travis-ci.org/clojit/clojit-cvm.svg?branch=master)](https://travis-ci.org/clojit/clojit-cvm)

[Status Report](https://clojit.github.io/clojit-tests/)

# How do we test?

In order to test our compiler we use the official clojure (1.7.0) compiler as a reference. We have a folder with test scripts and for each test script we call the reference compiler and compare the (console) output with the out of our own compiler/vm. If the output is the same, we call it a success, otherwise the test failed.

# Manual Testing

Clone the clojit-tests repoistory:

`git clone https://github.com/clojit/clojit-tests.git`

Change the wokring directory:

`cd clojit-tests`

Get a recent version of the compiler and the VM (was integrated into the JavaCode, but removed in order to test travis. May be added to the java code again):

`./setup.sh`

Use the gradlew-script to run the tests:

`./gradlew test -i`

The `-i` option provides more debug output (and actually shows the console output of the tests).

# Travis CI

We use Travis CI to automatically run our test cases for each commit. The build status is shown on top of this page (along with a link to the status report).

[Travis page](https://travis-ci.org/clojit/clojit-cvm)

## Structure

As we use different repositories for our test cases and for our compiler and the VM, the setup is a bit messy:

* The travis config (and a basic runscript) are located in the clojit-cvm repository. The runscript fetches the test suite from the clojit-tests repository, sets up the clojit compiler (from clojit-c) and the VM (from clojit-cvm) and runs the test suite. The runscript then pushes the results to the clojit-tests repository (branch: gh-pages).
* The test suite is located in the clojit-tests repository and contains everything needed to execute the tests.