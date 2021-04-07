# hinder Library Documentation

## About

To *hinder* something is to make doing that thing more difficult. I chose this name because it is an
antonym of [boost](https://www.boost.org/): my **second** favorite C++ library. Hopefully, hinder
also boosts your productivity despite the play on words! :wink:

In part this library is the evolution of an earlier attempt to modernize and then share code I have
written over the years. Also, I want to provide some capabilities that I wish were in the C++
standard, Boost, or other libraries. I would also be ecstatic if you contributed too!

## Goals

* Easy to use but hard to misuse.
* Flexible but clear, simple, and clean.
* High performance but clear, simple, and clean.
* Container friendly.
* Use the latest C++ standard, techniques, and practices.
* Prefer the standard library, libraries on track for standardization, or Boost.

## General Documentation

* **[CMake Options:](doc/cmake_options.md)** Set various build options.
* **[Dependencies:](./doc/dependencies.md)** Everything you need to build this library.
* **[Reference Containers:](./doc/containers.md)** Build and run containers with all of the 
  tools needed to build and test the hinder library.

## Component Documentation
* **[exception](./doc/exception.md):** Simplifies creating new exceptions, testing preconditions,
  testing postconditions, asserting invariants, throwing/catching exceptions, and formatting error
  messages (using libfmt). Also, supports structured exception messages.
* **misc:** An eclectic collection of useful code.
    * **[compiler](doc/compiler.md):** Macros and wrappers to make it easier to support
      multiple compilers and C++ versions.
    * **[units](./doc/units.md):** Useful conversions.





