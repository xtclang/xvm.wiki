# Introduction

An Ecstasy package, like a module, is a singleton `const` class. Packages are generally much simpler, and there's not a lot of complexity to a package, compared to a module. There is one exception: There is a fair bit of complexity involved in defining a package that exists to mount some other module inside of the current module.

# Organization

As discussed in the chapter on modules, packages form a hierarchy within a module. Packages are name-spaces within a module, just like directories are name-spaces within a file system.

When Ecstasy source code is organized on disk, a package is often represented by the presence of a directory. In other words, a sub-directory in a source tree implies the presence of a package of the same name. For example, in the [core "ecstasy" library](https://github.com/xtclang/xvm/tree/master/ecstasy), there is a sub-directory named "iterators":

    ./ecstasy
      |- src
         |- main
            |- x
               |- ecstasy.xtclang.org.x   <- contains the module definition code
               |- ecstasy.xtclang.org     <- directory containing the module contents
                  |- iterators            <- directory implying the presence of an "iterators" package
                     |- ...               <- classes contained within the "iterators" package
                  |- ...
 
The presence (and the presence alone!) of that sub-directory implies that there is a piece of code that looks like this, nested inside of the module:

    package iterators
        {
        }

That's about as simple as it gets.

Packages can in turn contain more packages and classes. Most of the time, those are organized hierarchically within the package's directory, but -- as is the case with modules -- the contained packages and classes can be textually contained within an explicit package class definition as well. This flexibility allows small class and type definitions to be included directly into the textual definition of the package, and allows the larger classes within the package to each have their own `.x` file.

To do this, the source code defining the package can be placed in its own `.x` file. To create an explicit package for the example above, one would add the `iterators.x` file into the module as follows:

    ./ecstasy
      |- src
         |- main
            |- x
               |- ecstasy.xtclang.org.x
               |- ecstasy.xtclang.org
                  |- iterators.x        <- contains the package definition code
                  |- iterators          <- directory containing the classes within the package
                     |- ...
                  |- ...

# Syntax

The syntax for declaring a package is the same syntax as declaring a class, except the keyword `package` is used instead of `class`:

    package collections
        {
        // all or some of the code for the package can go here
        }

This guide is intended to help developers quickly get acquainted with the language, and not as an exhaustive examination of all possible syntactic variations, so we won't go into arcane module examples with generic type parameters, constructor parameters, and so on. For future reference, just remember that all of the bells and whistles that can be applied to classes, can also be applied to packages.

Packages can be annotated, extend an existing class, implement interfaces, and incorporate mixins.

# Other Details about Packages

* Like a module, a package is a `const` class.

* Like a module, a package is a singleton class. This means that the runtime will automatically instantiate and hold on to one instance of each package class.

* Ecstasy automatically provides an implementation of the [Package](https://github.com/xtclang/xvm/blob/1f4bc0e25a4b99c97bfa1178e64b1e39d04ccf85/ecstasy/src/main/x/reflect/package.x#L120) interface for each package.

Next: Not sure yet.