# Introduction

An Ecstasy module is the unit of compilation, the unit of versioning, and the unit of deployment. As a result, a module is also a natural unit for project organization. As an example, here's a small portion of the layout of the [core "ecstasy" module](https://github.com/xtclang/xvm/tree/master/lib_ecstasy) from the Ecstasy project on GitHub:

    ./lib_ecstasy                  <- project
      |- src
      |  |- main
      |     |- resources           <- static resources 
      |     |  |- ...
      |     |- x                   <- source code
      |        |- ecstasy.x        <- module file
      |        |- ecstasy
      |           |- annotations
      |           |  |- Abstract.x
      |           |  |- Override.x
      |           |  |- Transient.x
      |           |- collections
      |           |  |- Array.x
      |           |  |- Collection.x
      |           |  |- List.x
      |           |  |- Set.x
      |           |- Boolean.x
      |           |- Const.x
      |           |- Enum.x
      |           |- Exception.x
      |           |- Object.x
      |           |- Service.x
      |           |- ...
      |- LICENSE
      |- README.md
      |- build.gradle.kts

Ecstasy source code is organized in `.x` files, which are text files using either ASCII or UTF-8 encoding. (All ASCII files are also legal UTF-8 files.) Ecstasy source files are organized hierarchically in a directory structure, matching the package structure within the module. In the example above, the "ecstasy" module contains packages such as "annotations" and "collections".

The compiled form of an Ecstasy module is an `.xtc` file. An `.xtc` file is analogous to a .NET assembly, a Java `.JAR` file, or an executable file (or `.dll`/`.so`) built from C or C++. The file contains a compiled intermediate representation (IR) of the source code, which is portable to any supported machine/OS combination. It also contains all of the resources specified by the source code, including templates, HTML, images, data and configuration files, and even entire directory trees. For most applications, it is desirable that the entire application _could_ be deployable as a single `.xtc` file.

# Organization

Like directories in a file system, modules are hierarchical. A module can contain packages and classes, and packages can in turn contain more packages and classes, and classes can contain more classes. And -- not surprisingly! -- modules and packages are actually just specialized classes themselves.

An entire module and everything that it contains _can_ be organized within a single `.x` file -- even if it contains thousands of packages and classes! At the other extreme, the module can be maximally spread out across files, with one file for each module, package, and class, organized in a directory hierarchy that corresponds to the module's own hierarchy. Or the organization can fall anywhere between those two extremes, with some packages and classes being split out into their own `.x` files and directories, and others defined "inline" within the parent module, package, or class definition.

This allows a developer to use a single file for a tiny module, like the "Hello World!" example. It also allows very large modules to be organized in a manner that is conducive to team development and version control systems. And it allows for small classes to be defined within the class' enclosing namespace, without requiring each class to be split out into a tiny files of its own.

Regardless of how that choice is made, and regardless of the number of directories and source files that make up a module, from the language's point of view, a module is treated as single unit, and it is compiled as if it were a single file. In other words, it would be an acceptable pre-processor implementation to take all of those files, and merge them together into one file (following the syntax rules of the language), and the compilation result would be identical (other than the file-name and line-number information used for stack traces and debugging).

There are two ways to name the file that contains the module declaration code:

* The default naming rule for the module file is the module name (either qualified like "`ecstasy.xtclang.org`", or unqualified like "`ecstasy`"), plus the `.x` extension. To split out any packages or classes that are nested within the module, they would be placed in a sub-directory whose name is the unqualified module name _without_ the `.x` extension. The following example shows the module `test`, a nested class `Profile` and package `util`, and a class `Runner` in the `util` package:

```
    ./testapp
      |- src
         |- main
            |- x
               |- test.x           <- module "test"
               |- test/
                  |- Profile.x     <- class "test.Profile"
                  |- util.x        <- package "test.util"
                  |- util/
                     |- Runner.x   <- class "test.util.Runner"
```

* (**Warning**: This organization is the currently supported model, but is likely to be deprecated and removed.) An alternative is to use the `module.x` filename for the module, and a directory with the package name to represent each package (with an optional `package.x` file to explicitly declare the corresponding package class).

```
    ./testapp
      |- src
         |- main
            |- x
               |- module.x       <- module "test"
               |- Profile.x      <- class "test.Profile"
               |- util/
                  |- package.x   <- package "test.util"
                  |- Runner.x    <- class "test.util.Runner"
```

* If the entire module is stuffed into a single `.x` file, then the name of the file does not have to match the name of the module. However, we recommended using the naming convention, with the file name matching the unqualified module name. Using the same example as above, the entire module would simply be in the file `test.x`.

# Syntax

The syntax for declaring a module is the same syntax as declaring a class, except the keyword `module` is used instead of `class`, and the name of the module can be qualified with a domain name indicating the organization responsible for the module:

    module commons.apache.org
        {
        // all the code for the entire module
        // could be placed right here
        }

As you can imagine, the use of the domain name as part of the qualified module name is intended to support Internet module repositories, private key module signing and public key module validation, and so on.

This guide is intended to help developers quickly get acquainted with the language, and not as an exhaustive examination of all possible syntactic variations, so we won't go into arcane module examples with generic type parameters, constructor parameters, and so on. For future reference, just remember that all of the bells and whistles that can be applied to classes, can also be applied to modules.

There is one fundamental difference, which bitten many first-time Ecstasy programmers: No code is permitted to be outside of the module structure itself, and that means that no statements -- _not even an import statement_ -- can occur in the module source code file before the module statement. For example, this is illegal:

    import ecstasy.collections.ReverseList; // <- error
    module MyApp
        {
        // ...
        }

While this is legal:

    module MyApp
        {
        import ecstasy.collections.ReverseList; // <- OK!
        // ...
        }

Modules can be annotated, extend an existing class, implement interfaces, and incorporate mixins. For example, the `Database` mixin from the `oodb.xtclang.org` module is used to indicate that a module is a database schema. However, to use that mixin, the using module must _mount_ the other module into its namespace as package, so that the name `Database` can be resolved:

    module AddressBookDB
            incorporates Database
        {
        package oodb import oodb.xtclang.org;
        import oodb.Database;
        // ...
        }

It is helpful to think of a module in the way that you would think of a storage drive: The module corresponds to the root of the storage, packages are like directories within that storage, and classes are like files in those directories. The analogy is flawed, but it does provide a basis for visualizing the structure of a module. For example, the following module `M` contains the package `P1` that contains the package `P2` that contains the class `C`:

    module M
        {
        package P1
            {
            package P2
                {
                class C
                    {
                    }
                }
            }
        }

# Other Details about Modules

* A module is a `const` class. Objects instantiated from `const` classes are automatically immutable, and Ecstasy automatically provides an implementation of the [Comparable](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/Comparable.x), [Orderable](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/Orderable.x), [Hashable](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/collections/Hashable.x), and [Stringable](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/text/Stringable.x) interfaces, as specified by the [Const](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/Const.x) interface. Obvious examples of other `const` classes include [String](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/text/String.x), [Int](https://github.com/xtclang/xvm/blob/master/ecstasy/src/main/x/numbers/Int64.x), and types like that. (We'll cover this topic in detail in a subsequent chapter.)

* A module is a singleton class. This means that the runtime will automatically instantiate and hold on to one instance of the module class, and no other instance of the module class can be created. Furthermore, it means that the singleton module instance is available by its name from anywhere within the module.

* Ecstasy automatically provides an implementation of the [Module](https://github.com/xtclang/xvm/blob/1f4bc0e25a4b99c97bfa1178e64b1e39d04ccf85/ecstasy/src/main/x/reflect/package.x#L120) interface for a module.

* Inside code, a reference to the current module is always available as `this:module`.

Next: [Creating your first package](./lang-package)