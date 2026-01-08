LuaSandbox is an extension for PHP 8.2 or later to allow safely
running untrusted Lua code from within PHP, which will generally
be faster than shelling out to a Lua binary and using inter-process
communication.

This extension has documentation in three different formats. When updating
the documentation in one place, remember to update the others as well.

## Platform support

The CPU time limit (`LuaSandbox::setCPULimit()`) and the profiler
(`LuaSandbox::enableProfiler()`) are built on POSIX per-process timers and a
per-thread CPU clock. `configure` probes for these, and reports the result as
`checking whether CPU time limits are supported`.

Where they are unavailable -- macOS, which has `clock_gettime()` but no
`timer_t`, and Windows -- the extension still builds, but `setCPULimit()` has
no effect, `getCPUUsage()` returns 0 and `enableProfiler()` returns false.
Untrusted Lua code can then loop forever, so such a build is for development
only. Tracked in [T240664](https://phabricator.wikimedia.org/T240664).

## On-wiki documentation

Installation of the extension and some examples are documented
[on mediawiki.org](https://www.mediawiki.org/wiki/LuaSandbox).

## PHPdoc style documentation

PHP interface documentation is provided via stub class definitions in
the stubs/ directory. These stubs may be used with IDEs that understand
PHPdoc documentation.

These stubs, along with a brief introduction in README.md, may be used
to generate online documentation using Doxygen. It should suffice to run
`doxygen` with no arguments.

## PHP DocBook documentation

Documentation in DocBook format is included in the
[LuaSandbox chapter](https://www.php.net/manual/en/book.luasandbox.php) in the
PHP manual.

To update this manual chapter, submit a pull request to
https://github.com/php/doc-en

