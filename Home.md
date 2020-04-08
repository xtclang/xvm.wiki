# Introduction

This is the documentation wiki for the Ecstasy language (xtclang) and the XVM.

Ecstasy is an Apache-licensed, 100% Open Source, general purpose programming language, designed to address the unique challenges of cloud computing and distributed devices. The language is designed to be easily accessible for developers who already know Java, C#, and similar languages. The runtime is designed for just-in-time (JIT), ahead-of-time (AOT), and Hotspot-style profile-driven adaptive compilation.

For articles discussing the language, its background, and a general overview, see the Ecstasy blog at [xtclang.org](https://xtclang.blogspot.com/2016/11/welcome-to-ecstasy-language-first.html).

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
* * * [InvocationExpression](./invocation-expression)
* * [ReferenceExpression](./reference-expression)
* * [PrimaryExpression](./primary-expression)
* * * [NameExpression](./name-expression")
* * * [NewExpression](./new-expression")
* * * [LiteralExpression](./literal-expression")
* * * [LambdaExpression](./lambda-expression")
* * * [StatementExpression](./statement-expression")
* * * [SwitchExpression](./switch-expression")
* * * [ToDoExpression](./todo-expression")
* * [TypeExpression](./type-expression)
* [Statements](./statements)
* * [Declaration Statement](./declaration-statement)
* * [`assert` Statement](./assert-statement)
* * [Assignment Statement](./assignment-statement)
* * [`break` Statement](./break-statement)
* * [`continue` Statement](./continue-statement)
* * [`do` Statement](./do-statement)
* * [Expression Statement](./expression-statement)
* * [`for` Statement](./for-statement)
* * [`if` Statement](./if-statement)
* * [`import` Statement](./import-statement)
* * [Labeled Statement](./labeled-statement)
* * [`return` Statement](./return-statement)
* * [Statement Block](./statement-block)
* * [`switch` Statement](./switch-statement)
* * [`try` Statement](./try-statement)
* * [`using` Statement](./using-statement)
* * [Variable Statement](./variable-statement)
* * [`while` Statement](./while-statement)

# Ecstasy Virtual Machine (XVM) Specification

* [Introduction](./xvm-introduction)
