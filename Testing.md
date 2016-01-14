We use Travis CI to automatically test the compiler and the VM.

# Manual Testing

Clone the clojit-tests repoistory:

`git clone https://github.com/clojit/clojit-tests.git`

Change the wokring directory:

`cd clojit-tests`

Use the gradlew-script to run the tests:

`./gradlew test -i`

The `-i` option provides more debug output (and actually shows the console output of the tests).

# Travis CI

- TODO