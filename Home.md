# Basic running
To generate output:
```
doxygen
```
This will look for a configuration file named `Doxyfile`. To use a non-default configuration file, specify name:
```
doxygen FooConfig
```

# Doxyfile

* `key = value` pairs
* Can be any name. Just need to specify when running `doxygen`
* Can generate one using `doxygen -g Doxyfile`
* Possible to run with a blank file:
```
touch Doxyfile
doxygen
```
* Will look for source files in current directory.
* Default output includes HTML and latex

