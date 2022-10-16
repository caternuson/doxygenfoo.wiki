# Overview

Process for generating better API documentation output from C++ code with doxygen markup.
```
.cpp/h -> doxygen -> XML -> sphinx+breathe -> HTML
```

# Software
  * [doxygen](https://doxygen.nl/)
  * [sphinx](https://www.sphinx-doc.org/en/master/)
  * [breathe](https://breathe.readthedocs.io/en/latest/) (a sphinx extension)

# doxygen Configuration
  * `Doxyfile`
  * `GENERATE_XML = YES`

# Sphinx Configuration
  * `index.rst`
  * add a breathe [directive](https://breathe.readthedocs.io/en/latest/directives.html)