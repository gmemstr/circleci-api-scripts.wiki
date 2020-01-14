As a part of the collection of scripts, some custom functionality was 
implemented to aide in both development and use of the tool. These are detailed
below.

Self updater
------------

The self-updating portion of the script framework is relatively straightforward.
First, we query the API of the version control provider being used, and check 
the latest commit hash against that stored in the `versions` file. This will 
immediately indicate whether we should bother proceeding or not. If we do need
to, we can then query the directory that contains the module files (in this 
case, `modules/`). We're checking for 1) files with a hash differing from that
in the versions file and 2) and missing files. If either of these conditions are
true, the file is downloaded and replaced locally. We then update the `versions`
file to reflect the new versions/hashes. In this way, the `versions` file acts
as a sort of lock file, which could help ensure consistancy of the modules 
directory later down the line. There are a couple of issues with this approach,
the most obvious one being overwriting changes to files that were made locally. 
This could be considered both a perk (revert broken changes) and a downside
(specific use-case modification is suddenly wiped out) - as such, this is a 
completely manual action, although a small notification when running non-module
commands might be helpful to indicate an update is available.

Testing framework
-----------------

A simple testing framework is pretty easy to implement in Python, surprisingly. 
Taking the time to learn Pytest or one of the other mainstream testing 
frameworks wasn't entirely worth the time investment versus taking a bit of time 
to write one. Test files are stored in the `tests` directory, and each test to
run is prefixed with `test-` to indicate it's purpose, followed by the name of 
the module or set of tests being run. For example, the `test-cci.py` file tests
functions from the `cci.py` helper module. When running the test command, first
we find all the files that match this pattern and gather them up. We then
import the module dynamically in the same way we do for the modules themselves,
gather all the functions prefixed with `test_`, and run them sequentially. These
functions can call some helper functions in the test module, `success` or 
`fail`, which will change the end exit code of the test suite. The test module
will also print the specific function that failed or succeeded. A single `test_`
function can call either of these whenever, so to help differentiate the passes
and fails an optional message can be passed along.