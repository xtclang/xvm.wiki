# Introduction

This is the documentation wiki for the Ecstasy language (xtclang) and the XVM.

Ecstasy is an Apache-licensed, 100% Open Source, general purpose programming language, designed to address the unique challenges of cloud computing and distributed devices. The language is designed to be easily accessible for developers who already know Java, C#, and similar languages. The runtime model is designed for just-in-time (JIT), ahead-of-time (AOT), and Hotspot-style profile-driven adaptive compilation.

To begin learning the Ecstasy language, start here: [Introduction to the Ecstasy Language](./lang-intro). These are the chapters of the book:

* [Introduction to the Ecstasy Language](./lang-intro)
* [Creating your first module](./lang-module)
* [Your first "Hello World!"](./lang-helloworld)
* [Understanding classes](./lang-classes)
* [Understanding types](./lang-types)
* [Basic building blocks](./core-types) (_in progress_)

For additional articles discussing the language, its background, and a general overview, see the Ecstasy blog at [xtclang.blogspot.com](https://xtclang.blogspot.com/2016/11/welcome-to-ecstasy-language-first.html):

* [Introduction](https://xtclang.blogspot.com/2019/04/signs-of-spring.html)
* [Modules Overview](https://xtclang.blogspot.com/2019/04/ecstasy-modules.html)
* [Security Model](https://xtclang.blogspot.com/2019/04/on-god-turtles-balloons-and-sandboxes.html)
* [Design Priorities](https://xtclang.blogspot.com/2019/04/explicit-intent-enumerating-priorities.html)
* [Hierarchical Organization](https://xtclang.blogspot.com/2019/04/on-hierarchical-organization.html)
* [How to assert yourself more](https://xtclang.blogspot.com/2019/06/how-to-assert-yourself-more.html)
* [Conditional Methods](https://xtclang.blogspot.com/2019/06/conditional-methods.html)
* [An Introduction to the Ecstasy Type System](https://xtclang.blogspot.com/2019/06/an-introduction-to-ecstasy-type-system.html)
* [A pointed paean for C](https://xtclang.blogspot.com/2019/06/a-pointed-paean-for-c.html)
* [The Quest for Equality](https://xtclang.blogspot.com/2019/06/the-quest-for-equality.html)
* [Null is no Exception](https://xtclang.blogspot.com/2019/07/null-is-no-exception.html)
* [Literally awesome!](https://xtclang.blogspot.com/2019/07/literally-awesome.html)
* [Duck!](https://xtclang.blogspot.com/2019/07/if-it-quacks.html)
* [A Pane in the Glass](https://xtclang.blogspot.com/2019/07/a-pane-in-glass.html)
* [Composition](https://xtclang.blogspot.com/2019/07/composition.html)
* [Hello World! (a working example!)](https://xtclang.blogspot.com/2019/08/hello-world.html)
* [More Turtles](https://xtclang.blogspot.com/2019/10/more-turtles.html)
* [Coming from Java](https://xtclang.blogspot.com/2020/01/coming-from-java.html) & [Part 2](https://xtclang.blogspot.com/2020/01/coming-from-java-part-ii.html) & [Part 3](https://xtclang.blogspot.com/2020/01/coming-from-java-part-iii.html)
* [What is a Property?](https://xtclang.blogspot.com/2021/05/what-is-property.html)
* [What is a type?](https://xtclang.blogspot.com/2021/06/what-is-type.html)
* [It's the little things ...](https://xtclang.blogspot.com/2021/08/its-little-things.html)
* [How to use the Ecstasy Debugger](https://xtclang.blogspot.com/2021/09/how-to-use-ecstasy-debugger.html)

Ecstasy is composed of:

* The Ecstasy programming language;
* The Ecstasy core library (_currently in development_);
* Compiler and assembler;
* A compact, portable intermediate format (IL/IR);
* A managed runtime (_currently a proof-of-concept_).

Constructive contributions to, suggestions about, and requests for clarification on this wiki are welcome.

# Ecstasy Language Specification

* [Introduction](./introduction)
* [Expressions](./expressions)
* * [ElseExpression](./else-expression)
* * [TernaryExpression](./ternary-expression)
* * [OrExpression](./or-expression)
* * [AndExpression](./and-expression)
* * [EqualityExpression](./equality-expression)
* * [RelationalExpression](./relational-expression)
* * [RangeExpression](./range-expression)
* * [BitwiseExpression](./bitwise-expression)
* * [AdditiveExpression](./additive-expression)
* * [MultiplicativeExpression](./multiplicative-expression)
* * [ElvisExpression](./elvis-expression)
* * [PrefixExpression](./prefix-expression)
* * [PostfixExpression](./postfix-expression)
* * * [NotNullExpression](./not-null-expression)
* * * [TypeCheckExpression](./type-check-expression)
* * * [SequentialExpression](./sequential-expression)
* * * [ArrayAccessExpression](./array-access-expression)
* * * [InvocationExpression](./invocation-expression) (wip)
* * [ReferenceExpression](./reference-expression)
* * [PrimaryExpression](./primary-expression)
* * * [NameExpression](./name-expression) (wip)
* * * [NewExpression](./new-expression) (wip)
* * * [LiteralExpression](./literal-expression) (wip)
* * * [LambdaExpression](./lambda-expression) (wip)
* * * [StatementExpression](./statement-expression) (wip)
* * * [SwitchExpression](./switch-expression) (wip)
* * * [ToDoExpression](./todo-expression)
* * [TypeExpression](./type-expression) (wip)
* [Statements](./statements)
* * [Declaration Statement](./declaration-statement)
* * [`assert` Statement](./assert-statement)
* * [Assignment Statement](./assignment-statement)
* * [`break` Statement](./break-statement)
* * [`continue` Statement](./continue-statement)
* * [`do` Statement](./do-statement)
* * [Expression Statement](./expression-statement) (wip)
* * [`for` Statement](./for-statement)
* * [`if` Statement](./if-statement)
* * [`import` Statement](./import-statement) (wip)
* * [Labeled Statement](./labeled-statement) (wip)
* * [`return` Statement](./return-statement) (wip)
* * [Statement Block](./statement-block)
* * [`switch` Statement](./switch-statement) (wip)
* * [`try` Statement](./try-statement) (wip)
* * [`using` Statement](./using-statement) (wip)
* * [Variable Statement](./variable-statement) (wip)
* * [`while` Statement](./while-statement)

# Ecstasy Virtual Machine (XVM) Specification

* [Introduction](./xvm-introduction)
