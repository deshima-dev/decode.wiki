**INFO: this page is for De:code comitters.**
De:code Software team use [Sphinx][sphinx] to create documentation.
This page describes how to build the documentation after some releases.

[sphinx]: http://www.sphinx-doc.org/ja/stable/

## About the documentation

The documentation is a series of HTML files under `/docs`.
This directory has a unique URL, https://deshima-dev.github.io/decode by a functionality of GitHub Pages.
You can see the settings of GitHub Pages at `Settings > GitHub Pages` in this repository.

The build is executed by running shell a shell script under `/docs/_project`.
This calls some Sphinx commands, so it requires some Python packages which can be installed by pip:

```
$ pip install sphinx sphinx_rtd_theme
```

where latter one is a theme package.

## Test build

## Build