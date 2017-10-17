# Overview

The current python implementation of OTIO has been super helpful for defining the library and getting studio needs settled, but in order to integrate the library into vendor tools, a C/C++ implementation is required.  We don't want to give up the python API, however, so the plan is to port the library to C/C++ with a python wrapper that implements an interface to the library as it currently stands; existing code shouldn't notice the switch.  We can use the existing unit tests to vet the implementation and make sure that it matches the python API.

There are several options for how to wrap C/C++ in python, the intent of this wiki is to discuss the options we see and their pros/cons.

# Python C-API

link: [Python C-API](https://docs.python.org/2/c-api/index.html)

Pros:

* No extra dependencies

Cons:

* Extremely boilerplate heavy
* Have to manually build every part of the binding
* For users of boost, the bindings won't be directly compatible with boost bindings. 
* Error prone: less type-safe and the reference counting must be manually done

# Boost-Python

link: [Boost-python](http://www.boost.org/doc/libs/1_64_0/libs/python/doc/html/index.html)

Pros:

* High level binding
* Established, familiarity around the industry, reasonably popular

Cons:

* Heavy dependency to add to projects if they aren't already using boost
 
# PyBind11

link: [PyBind11 Github](https://github.com/pybind/pybind11)

Pros:

* High level binding
* Takes advantage of C++11/17 features to make wrapping even more terse (if they're available)
* Can be embedded in the project without requiring Boost

Cons:

* For users of boost, the bindings won't be directly compatible with boost bindings.
* Newer and less established than other options.