# Introduction

An Ecstasy module is the unit of compilation, the unit of versioning, and the unit of deployment. As a result, a module is also a natural unit for project organization. As an example, here's a portion of the layout of the [core "ecstasy" module](https://github.com/xtclang/xvm/tree/master/ecstasy) from the Ecstasy project on GitHub:

    ./ecstasy
      |- src
      |  |- main
      |     |- resources
      |     |  |- ...
      |     |- x
      |        |- module.x
      |        |- annotations
      |        |  |- Abstract.x
      |        |  |- Override.x
      |        |  |- Transient.x
      |        |- collections
      |        |  |- Array.x
      |        |  |- Collection.x
      |        |  |- List.x
      |        |  |- Set.x
      |        |- Boolean.x
      |        |- Const.x
      |        |- Enum.x
      |        |- Exception.x
      |        |- Object.x
      |        |- Service.x
      |        |- ...
      |- LICENSE
      |- README.md
      |- build.gradle.kts

Ecstasy source code is organized in `.x` files, in text form using either an ASCII or UTF-8 encoding. (An ASCII encoded file can be considered a UTF-8 encoded file that only uses the Unicode code-points up to 0x7F.) The files are organized hierarchically in a directory structure, matching the package structure within the module. In the example above, the "ecstasy" module contains packages such as "annotations" and "collections".

The compiled form of an Ecstasy module is an `.xtc` file. An `.xtc` file is analogous to a .NET assembly, a Java `.JAR` file, or an executable (or `.dll`/`.so`) built from C or C++. The file contains a compiled intermediate representation (IR) of the source code, which is portable to any supported machine/OS combination. It also contains all of the resources specified by the source code, including templates, HTML, images, data and configuration files, and even entire directory trees. For most applications, the goal is that the entire application could be deployed as a single `.xtc` file.

