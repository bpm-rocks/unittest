BPM Library: UnitTest
=====================

A small, lightweight unit testing framework for Bash functions and shell commands. Each test case runs in four contexts (default, loose, strict and strict-ignored), so code is checked the way callers may run it. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging; it needs the [is], [assign], [strict] and [time] libraries.

    #!/usr/bin/env bash
    . bpm
    bpm::include unittest
    unittest::run

    unittest::case::two-plus-two-equals-four() {
        [[ "$((2 + 2))" == 4 ]]
    }

Save it as `test/simple-math.test` and run it with `bash test/simple-math.test` (or make it executable and run it), or run every file with `unittest test/*.test`:

    ....
    4 passed, 0 failed in 0.024341684 seconds.

The four dots are the one test case in the four contexts. A failing test makes the run exit with 2 (1 when there are no test cases), so it works well in CI.

It is a lighter alternative to [Bats](https://github.com/bats-core/bats-core) that runs without warnings under `set -eE` and does not preprocess your files. Test results are return codes, as usual in Bash, instead of assertion functions as in [`assert.sh`](https://github.com/lehmannro/assert.sh) or [`shunit2`](https://github.com/kward/shunit2): use `[[` to compare values.


Installation
============

Add to your `bpm.ini` file the following development dependency.

    [devDependencies]
    unittest=^2.0.0

    [scripts]
    test=unittest test/*.test

Run `bpm install` to add the library, its dependencies and the `unittest` command (in `bpm-modules/.bin/`). `bpm run test` runs the tests. Without a `bpm.ini` file, `bpm install unittest` installs it for your user, with the command in `~/.bpm/.bin/`.


Requirements
============

* Bash 3.2 or newer.
* bpm 2.x (`bpm=>=2.0.0 <3.0.0` in `bpm.ini`). Test files and the `unittest` command load the library with `. bpm` and `bpm::include unittest`, so bpm must be in `PATH`. bpm 1.x installs unittest 1.x.
* [is], [assign], [strict] and [time] `^2.0.0`, installed with it.


Test Cases
==========

A test case is a single unit test of your function or program. It must start with `unittest::case::` and be a valid function name. Here is another that confirms a file exists.

    unittest::case::data-file-is-downloaded() {
        curl -o data.file http://example.com/data.file
        [[ -f data.file ]]
    }

The return status of the function will often be the value from the test (`[[`) command at the end of the script. When strict mode is enabled (more on that later), the `curl` command will fail because of the invalid URL and the test will never proceed to the `[[` command.

If you must check multiple aspects, make sure that you include `return` statements. Here's an example that tests for the presence of keywords.

    unittest::case::keywords() {
        local contents

        contents=$(curl ./data-file) || return 1
        [[ "$contents" == *keyword* ]] || return 1
        [[ "$contents" == *another_keyword* ]]
    }

In this example we show how to use `return` because of the `strict-ignored` test mode. Just make sure that any command that should determine the outcome of the test is either last or has a `return` statement and everything should be golden.

When test cases are executed, they all have the following set up:

* The current working directory is where the test case's file is located.
* A `unittest::setup` function will have been executed.
* When the test ends, a `unittest::teardown` function will run, regardless of the test results.
* A `$UNITTEST_MODE` variable is set so the test can handle specific modes differently, and `$UNITTEST_FUNCTION` holds the name of the test case.
* Each test case runs in a subshell, so variables it sets, directories it changes to, and other changes do not affect the next test case.
* Standard input is `/dev/null`. Tests run through [`strict`]'s `strict::run`, which runs commands as background jobs. If a test needs input, redirect it from a file or use a here-string.

Functions whose names look like a misspelled test case or setup function, such as `unitTest::case::something`, `unittest::cases::something` or `unittest::setUp`, are never run. The test runner writes a warning about them to stderr but does not fail because of them.

Unit tests must have unique names. This is because you are simply running Bash functions and Bash doesn't allow for you to have two identical function names. Names can be reused and repeated in different files. The restriction is only regarding the test names in a single file.


Test Contexts
-------------

Bash can operate in different contexts, so the testing framework supports testing in all of these:

* `default` - Use the current environment's settings.
* `loose` - Use `set +eEu +o pipefail` to disable any sort of error catching.
* `strict` - Use `set -eEu -o pipefail` to enable all possible error catching.
* `strict-ignored` - Identical to `strict`, except Bash is set up to be in the special context where error checking is completely ignored.

When `strict` is running, a test like this will fail. It's in `example/test-contexts.test`. This one test case will report a message like `$1: unbound variable` as expected when executing in `strict` mode.

    unittest::case::undefined-variable() {
        echo "$1" &> /dev/null
    }

The `strict-ignored` mode is a bit weird because other types of errors do not trigger errors. To illustrate what I mean, here is another test. Again, it's a portion of `example/test-contexts.test`.

    unittest::case::command-fails-but-next-command-works() {
        local result="$(
            set +eE
            trap - ERR
            (
                set -eE
                false
                echo "Should not get here with 'exit immediately' enabled"
            )
        )"
        if [[ -n "$result" ]]; then
            echo "$UNITTEST_MODE output: $result"
            return 1
        fi
    }

If you walk through the code you will see that the `$result` will contain the output of whatever the subshells provide. The first subshell turns off error handling. It does this so the result can be captured. A second subshell is started where the errors are enabled again and then `false` is executed. Normally one would expect that program execution will stop, so the `echo` simply states that as a comment.

When the test is executed, there is a state where Bash will fail the above test. There's a better write-up about it in the [`strict`] library. Don't take my word for it, run `example/test-contexts.test` yourself and see it in action!

You can change the modes that are tested for a suite by adding one line to the beginning of your test file.

    #!/usr/bin/env bash
    . bpm
    bpm::include unittest

    # This is the line you must add. Specify any combination of the
    # available modes here.
    unittest::setModes strict loose

    unittest::run


Test Suites
===========

A collection of related tests is called a suite. For this software, all of those tests are together in a single file. You can run multiple unit tests in one suite and you can run multiple suites together to fully test your software.


Unit Test Setup and Tear Down
-----------------------------

Each suite share a setup and tear down function. If you need to assign environment variables, prepare files, or load a library then `unittest::setup` is the right spot. Likewise, cleaning up temporary files or restoring a database would be good in a `unittest::teardown` function.

    # Set an environment variable, create a temporary file.
    unittest::setup() {
        export TEMPFILE=$(mktemp)
    }

    # Delete the temporary file
    unittest::teardown() {
        rm -f "$TEMPFILE"
    }

Be careful with `declare` and `local` in `unittest::setup`, including in files that `unittest::setup` loads with `.` or `source`. Inside a function, `declare` creates a local variable, so the variable disappears when `unittest::setup` returns and the tests can't see it. Use a plain assignment (`myVar=value` or `myArray=(one two)`), or `declare -g` if you only support Bash 4.2 and newer. Associative arrays need `declare -A`, so declare them at the top of the test file, outside of any function, and fill them in `unittest::setup`.

    unittest::setup() {
        # Does not work - only exists inside unittest::setup.
        declare -a fruits=(apple banana)

        # Works - the tests can use this variable.
        vegetables=(carrot pea)
    }

The `unittest::setup` function always runs just before a test executes. `unittest::teardown` always runs just after a test executes, even when the test fails. If `unittest::setup` returns an error, the test runner will catch it, flag the test as having failed, and not run the test. Only the return status of `unittest::setup` is checked, so put any command that could fail last or add `|| return 1` to it. When there is an error in the tear down function, it also will get caught and reported as a test failure.


API
===

Test files usually only call `unittest::run`, and optionally `unittest::setModes`. Test files define these functions:

* `unittest::case::NAME` - A test case. It passes when it returns 0.
* `unittest::setup` - Optional. Runs before each test case; when it fails, the test fails without running.
* `unittest::teardown` - Optional. Runs after each test case, even when it failed; when it fails, the test fails.

The library provides:

* `unittest::run` - Runs the test cases of the file that calls it and shows the results. When the file is run by the `unittest` command or as part of a suite, it does nothing. When the file was run directly, it exits with the result.
* `unittest::runSuite FILE...` - Runs every file as one suite and shows the total. This is what the `unittest` command does. Returns 0 when all tests passed, 1 when there were no test cases, 2 when a test failed.
* `unittest::setModes [MODE...]` - Picks the contexts to run tests in: `default`, `loose`, `strict`, `strict-ignored`. Without modes, all four. Can also be set with the `UNITTEST_MODES` array before running.
* `unittest::runSet VAR FILE`, `unittest::runTest NAME MODE`, `unittest::addResults VAR ...`, `unittest::showResults PASS FAIL ... TIME`, `unittest::getTestFunctions VAR`, `unittest::resetTestSet`, `unittest::colorText COLOR TEXT` - Building blocks of the above, documented in `libunittest`.

While a test runs, `UNITTEST_MODE` holds the mode and `UNITTEST_FUNCTION` the name of the test case.


Upgrading from 1.x
==================

Test files do not change. Version 2.0.0 is packaged for bpm 2:

* It needs bpm 2.0.0 or newer (`bpm=>=2.0.0 <3.0.0`). Install bpm 2 and use `unittest=^2.0.0` in `[devDependencies]`.
* `libunittest` no longer runs `. bpm` and `bpm::include` for its dependencies when it is loaded. `bpm::include unittest` loads `is`, `assign`, `strict` and `time` 2.x from `bpm.ini`.
* Through `time` 2.0.0, the high-resolution timer is picked on its first use instead of when the library is loaded.


License
=======

This project is placed under an [MIT License](LICENSE.md).


[assign]: https://github.com/bpm-rocks/assign
[is]: https://github.com/bpm-rocks/is
[`strict`]: https://github.com/bpm-rocks/strict
[strict]: https://github.com/bpm-rocks/strict
[time]: https://github.com/bpm-rocks/time
