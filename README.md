# USearch - Approximate nearest neighbors search and clustering C++ library

This is a `build2` package repository for [`USearch`](https://github.com/unum-cloud/USearch),
an approximate nearest neighbors search and clustering C++ library.

This file contains setup instructions and other details that are more
appropriate for development rather than consumption. If you want to use
`USearch` in your `build2`-based project, then instead see the accompanying
[`PACKAGE-README.md`](libusearch/PACKAGE-README.md) file.

The development setup for `USearch` uses the standard `bdep`-based workflow.
For example:

```
git clone --recurse-submodules https://github.com/build2-packaging/USearch.git
cd USearch

bdep init -C @gcc cc config.cxx=g++
bdep update
bdep test
```
