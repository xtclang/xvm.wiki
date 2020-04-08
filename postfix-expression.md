In general, the term _postfix expression_ is used to describe a unary operator that immediately follows an expression. Ecstasy has six operators that it combines into the PostfixExpression construct:

    a()
    a[]
    a.
    a?
    a++
    a--

The form `a.` is further sub-divided into four expressions; here is the expanded list of forms:

| Op         | Expression                                         | Description                    |
|------------|----------------------------------------------------|--------------------------------|
| `a()`      | [InvocationExpression](./invocation-expression)    | invoke method or function      |
| `a[]`      | [ArrayAccessExpression](./array-access-expression) | access or update array element |
| `a.`_name_ | [NameExpression](./name-expression)                | identity or member specifier   |
| `a.is`     | [TypeCheckExpression](./type-check-expression)     | type test                      |
| `a.as`     | [TypeCheckExpression](./type-check-expression)     | type assertion                 |
| `a.new`    | [NewExpression](./new-expression)                  | virtual child creation         |
| `a?`       | [NotNullExpression](./not-null-expression)         | arc if value is null           |
| `a++`      | [SequentialExpression](./sequential-expression)    | post-increment                 |
| `a--`      | [SequentialExpression](./sequential-expression)    | post-decrement                 |

<pre>
    <i>PostfixExpression</i>:
        <i><a href="./primary-expression">PrimaryExpression</a></i>
        <i>PostfixExpression</i> ( <i>Arguments</i><sub>opt</sub> )
        <i>PostfixExpression</i> <i>ArrayIndexes</i>
        <i>PostfixExpression</i> .is ( <i><a href="./type-expression">TypeExpression</a> )
        <i>PostfixExpression</i> .as ( <i>TypeExpression</i> )
        <i>PostfixExpression</i> .new <i>TypeExpression</i> ( <i>Arguments</i><sub>opt</sub> )
        <i>PostfixExpression</i> . &<sub>opt</sub> <i>Name</i> <i>TypeParameterTypeList</i><sub>opt</sub>
        <i>PostfixExpression</i> <i><b>NoWhitespace</b></i> ?
        <i>PostfixExpression</i> ++
        <i>PostfixExpression</i> --

    <i>TypeParameterTypeList</i>:
        < <i>TypeExpressionList</i> >

    <i>TypeExpressionList</i>:
        <i>TypeExpressionListElement</i>
        <i>TypeExpressionList</i> , <i>TypeExpressionListElement</i>
    
    <i>TypeExpressionListElement</i>:
        <i>TypeParameterTypeList</i>
        <i>TypeExpression</i>
</pre>


From InvocationExpression:

<pre>
    <i>Arguments</i>:
        <i>Argument</i>
        <i>Arguments</i> , <i>Argument</i>

    <i>Argument</i>:
        <i>NamedArgument</i><sub>opt</sub> <i>ArgumentExpression</i>

    <i>ArgumentExpression</i>:
        _
        < <i>TypeExpression</i> > _
        <i>Expression</i>

    <i>NamedArgument</i>:
        <i>Name</i> =
</pre>

From ArrayAccessExpression:

<pre>
    <i>ArrayIndexes</i>:
        [ <i>ExpressionList</i> ]
        
    <i>ExpressionList</i>:
        <i>Expression</i>
        <i>ExpressionList</i> , <i>Expression</i>
</pre>

