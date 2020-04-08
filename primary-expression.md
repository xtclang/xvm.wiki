Description coming soon.

<pre>
    <i>PrimaryExpression</i>:
        &<sub>opt</sub> construct<sub>opt</sub> <i>QualifiedName</i> <i>TypeParameterTypeList</i><sub>opt</sub>
        <i><a href="./new-expression">NewExpression</a></i>
        <i><a href="./literal-expression">LiteralExpression</a></i>
        <i><a href="./lambda-expression">LambdaExpression</a></i>
        <i><a href="./statement-expression">StatementExpression</a></i>
        <i><a href="./switch-expression">SwitchExpression</a></i>
        <i><a href="./todo-expression">ToDoExpression</a></i>
        throw <i>TernaryExpression</i>
        assert
        ( <i>Expression</i> )
        _
</pre>

From NameExpression:

<pre>
    <i>QualifiedName</i>:
        <i>Name</i>
        <i>QualifiedName</i> . <i>Name</i>
</pre>

From PostfixExpression:

<pre>
    <i>TypeParameterTypeList</i>:
        < <i>TypeExpressionList</i> >

    <i>TypeExpressionList</i>:
        <i>TypeExpressionListElement</i>
        <i>TypeExpressionList</i> , <i>TypeExpressionListElement</i>
    
    <i>TypeExpressionListElement</i>:
        <i>TypeParameterTypeList</i>
        <i>TypeExpression</i>
</pre>