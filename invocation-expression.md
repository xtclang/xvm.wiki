Description coming soon.

This expression has four responsibilities:

1. Selects the method or function that the expression `a` refers to;
2. Optionally binds a method to a target reference;
3. Optionally binds one or more parameters;
4. Optionally calls the function.


<pre>
    <i>InvocationExpression</i>
        <i>PostfixExpression</i> ( <i>Arguments</i><sub>opt</sub> )

    <i>Arguments</i>:
        <i>Argument</i>
        <i>Arguments</i> , <i>Argument</i>

    <i>Argument</i>:
        <i>NamedArgument</i><sub>opt</sub> <i>ArgumentExpression</i>

    <i>ArgumentExpression</i>:
        _
        < <i><a href="./type-expression">TypeExpression</a></i> > _
        <i>Expression</i>

    <i>NamedArgument</i>:
        <i>Name</i> =
</pre>
