# Introduction

This is the documentation wiki for the Ecstasy language (xtclang) and the XVM.

Ecstasy is an Apache-licensed, 100% Open Source, general purpose programming language, designed to address the unique challenges of cloud computing and distributed devices. The language is designed to be easily accessible for developers who already know Java, C#, and similar languages. The runtime model is designed for just-in-time (JIT), ahead-of-time (AOT), and Hotspot-style profile-driven adaptive compilation.

To begin learning the Ecstasy language, start here: [Introduction to the Ecstasy Language](./lang-intro).

For additional articles discussing the language, its background, and a general overview, see the Ecstasy blog at [xtclang.org](https://xtclang.blogspot.com/2016/11/welcome-to-ecstasy-language-first.html).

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
