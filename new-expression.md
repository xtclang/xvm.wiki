Description coming soon.

<pre>
    <i>NewExpression</i>:
        new <i><a href="./type-expression">TypeExpression</a></i> ( <i>Arguments</i><sub>opt</sub> ) <i>AnonClassBody</i><sub>opt</sub>

    <i>AnonClassBody</i>:
        { <i><a href="./type-composition-components">TypeCompositionComponents</a></i> }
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
