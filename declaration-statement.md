A declaration statement is a statement that is used to define part of an Ecstasy type system. Generally speaking, this is how classes and types and their constituent members are declared and defined in Ecstasy. There are eight different specialized forms of a class: `module`, `package`, `class`, `const`, `enum`, `service`, `mixin`, and `interface`. Constituent members include classes, properties, constants, methods, functions, and type definitions (`typedefs`).

A declaration statement always acts as a structural scope. A declaration statement occurring within a method body also acts as capturing scope.

Unlike other statements, a declaration statement is not required to be reachable. A declaration statement completes if and only if it is reachable.

<pre>    <i>DeclarationStatement</i>:
        <a href="./module-declaration-statement"><i>ModuleDeclarationStatement</i></a>
        <a href="./package-declaration-statement"><i>PackageDeclarationStatement</i></a>
        <a href="./class-declaration-statement"><i>ClassDeclarationStatement</i></a>
        <a href="./const-declaration-statement"><i>ConstDeclarationStatement</i></a>
        <a href="./enum-declaration-statement"><i>EnumDeclarationStatement</i></a>
        <a href="./service-declaration-statement"><i>ServiceDeclarationStatement</i></a>
        <a href="./mixin-declaration-statement"><i>MixinDeclarationStatement</i></a>
        <a href="./interface-declaration-statement"><i>InterfaceDeclarationStatement</i></a>
        <a href="./typedef-declaration-statement"><i>TypedefDeclarationStatement</i></a>
        <a href="./property-declaration-statement"><i>PropertyDeclarationStatement</i></a>
        <a href="./method-declaration-statement"><i>MethodDeclarationStatement</i></a></pre>
