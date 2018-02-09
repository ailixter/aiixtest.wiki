# Command Line #
```
$ php aiixtest.php [-switches] <test-path> [test*]
```

`<test-path>` is a path to test directory of following structure:
```
my-tests
    |
    \-init
    |   |
    |   \-(initialization files)*
    |
    \-test
        |
        \-(test files)+
```
Examples:

`$ php aiixtest.php my-tests`

`$ php aiixtest.php projects/my-project/tests`

The commands run _all tests_ at the path _in alphabetical order_ (see also...).

## Run Specific Test(s) ##
Specify test(s) after the path as filenames _without extension_ (which is always `.php`).

For example:

`$ php aiixtest.php my-tests test3 test1 test2`

runs `test3.php`, `test1.php` and `test2.php` _in that order_.

## Command Line Switches ##

Switches are provided in short `-X` form, `-X -Y -Z` and `-XYZ` are the same, letter case matters.

To **suppress** logging the specific testing info:
- `I` – initialization stage output, such as `echo`, `print` and others produce*;
- `W` – the listing of initialized shared variables if any;
- `T` – testing stage output (such as `echo`, `print` and others produce)*;
- `V` – the listing of individual test variables if any;
- `C` – the listing of test code (merely php);
- `R` – the listing of variables that a test would return _if it failed_.

- `H` – to show a short heading for the test (filename only) instead of full.

- `X` – suppress any logging of successful tests, _showing failed ones only_; a test's output and vars' listing are always suppressed (implies `TV`)*.

It can be combined with the others above, for example:
- `XC` – no code listing as well;
- `XCH` - short heading as well.

A special case useful for a brief testing is
- `XR` – no code, no vars, simple one-line output 

`<filename> FAILED!` 

- `d` – delete old and do not create new cached results for checking.
- `i` – overwrite old cached results for checking.
- `f` – force above switches even if result handling was explicitly specified in a test.

---------------
`*` – currently it suppresses error messages as well, be warned.