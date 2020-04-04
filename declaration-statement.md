A declaration statement is a statement that is used to define part of an Ecstasy type system. Generally speaking, this is how classes and types and their constituent members are declared and defined in Ecstasy. There are eight different specialized forms of a class: `module`, `package`, `class`, `const`, `enum`, `service`, `mixin`, and `interface`. Constituent members include classes, properties, constants, methods, functions, and type definitions (`typedefs`).

A declaration statement always acts as a structural scope. A declaration statement occurring within a method body also acts as capturing scope.

Unlike other statements, a declaration statement is not required to be reachable. A declaration statement completes if and only if it is reachable.

<pre>    DeclarationStatement:
        <a href="./module-declaration-statement">ModuleDeclarationStatement</a>
        <a href="./package-declaration-statement">PackageDeclarationStatement</a>
        <a href="./class-declaration-statement">ClassDeclarationStatement</a>
        <a href="./const-declaration-statement">ConstDeclarationStatement</a>
        <a href="./enum-declaration-statement">EnumDeclarationStatement</a>
        <a href="./service-declaration-statement">ServiceDeclarationStatement</a>
        <a href="./mixin-declaration-statement">MixinDeclarationStatement</a>
        <a href="./interface-declaration-statement">InterfaceDeclarationStatement</a>
        <a href="./typedef-declaration-statement">TypedefDeclarationStatement</a>
        <a href="./property-declaration-statement">PropertyDeclarationStatement</a>
        <a href="./method-declaration-statement">MethodDeclarationStatement</a></pre>
