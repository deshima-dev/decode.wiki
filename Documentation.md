**INFO: this page is for De:code comitters.**
DESHIMA Software Team use [Sphinx][sphinx] to create the De:code documentation.
This page describes how to build a new documentation after some releases.

[sphinx]: http://www.sphinx-doc.org/ja/stable/
[decode]: https://github.com/deshima-dev/decode

## About the documentation

The documentation is a series of HTML files under `/docs`.
This directory has a unique URL, https://deshima-dev.github.io/decode by a functionality of GitHub Pages.
You can see the settings of GitHub Pages at `Settings > GitHub Pages` of [deshima-dev/decode][decode].

The build is executed by running a shell script under `/docs/_project` on your local repository.
This calls some Sphinx commands, so it requires some Python packages, which can be installed by pip:

```
$ pip install sphinx sphinx_rtd_theme
```

where the latter is a theme package.
There are two shell scripts for test build and main build respectively.
Read the following section before you run these scripts.

## Test build

Test build is a build to create `/testdocs` directory and the documentation files in it.
This affect nothing to `/docs`, so it is useful to have a look at a new documentation before main build.
The shell script for test build is `/docs/_project/testbuild.sh`.

```
$ cd /docs/_project
$ ./testbuild.sh
```

## Main build

Main build is a build to (re)create the documentation files in `/docs`,
which are what we can see at https://deshima-dev.github.io/decode.
This forcibly rewrite all the documentation files,
so we strongly recommend to do a test build before main build.
The shell script for test build is `/docs/_project/build.sh`.

```
$ cd /docs/_project
$ ./build.sh
```