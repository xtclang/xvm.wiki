The `for` statement is generally used to loop over a range of values or the contents of a data structure, executing a block of code for each loop iteration. It is, in many ways, a construct of convenience, intended to eliminate a few lines of code that would be necessary to accomplish the same result with a `while` or `do` statement. As such, its purpose is to assist both in the writeability and readability for a number of common patterns in looping code, while helping to reduce errors.

There are two forms of the ForStatement, based on two different forms of the ForCondition. The first is the traditional C-style `for` condition that has a separate initialization, test, and modification section. The second is the "for-each" style that specifies a range of values or a value of a _container type_ whose values are to be iterated. These two forms will be explored separately, below.

<pre>    <i>ForStatement</i>:
        for ( <i>ForCondition</i> ) <i>StatementBlock</i>
    
    <i>ForCondition</i>:
        <i>VariableInitializationList</i><sub>opt</sub> ; <i>ConditionList</i><sub>opt</sub> ; <i>VariableModificationList</i><sub>opt</sub>
        <i>OptionalDeclaration</i> : <i>Expression</i>
        ( <i>OptionalDeclarationList</i> , <i>OptionalDeclaration</i> ) : <i>Expression</i>
    
    <i>VariableInitializationList</i>:
        <i>VariableInitializer</i>
        <i>VariableInitializationList</i> , <i>VariableInitializer</i>
    
    <i>VariableInitializer</i>:
        <i>OptionalDeclaration</i> = <i>Expression</i>
        ( <i>OptionalDeclarationList</i> , <i>OptionalDeclaration</i> ) = <i>Expression</i>
    
    <i>VariableModificationList</i>:
        <i>VariableModification</i>
        <i>VariableModificationList</i> , <i>VariableModification</i>
    
    <i>VariableModification</i>:
        <i>Assignment</i>
        <i>Expression</i></pre>

From [IfStatement](./if-statement):

<pre>    <i>ConditionList</i>:
        <i>Condition</i>
        <i>ConditionList</i> , <i>Condition</i>

    <i>Condition</i>:
        <i>Expression</i>
        <i>OptionalDeclaration</i> <i>ConditionalAssignmentOp</i> <i>Expression</i>
        ( <i>OptionalDeclarationList</i> , <i>OptionalDeclaration</i> ) <i>ConditionalAssignmentOp</i> <i>Expression</i>

    <i>ConditionalAssignmentOp</i>:
        :=
        ?=</pre>

And from [VariableStatement](./variable-statement):

<pre>    <i>OptionalDeclarationList</i>:
        <i>OptionalDeclaration</i>
        <i>OptionalDeclarationList</i> , <i>OptionalDeclaration</i>

    <i>OptionalDeclaration</i>:
        <i>Assignable</i>
        <i>VariableTypeExpression</i> <i>Name</i>

    <i>VariableTypeExpression</i>:
        val
        var
        <i>TypeExpression</i>

    <i>Assignable</i>:
        <i>Name</i>
        <i>TernaryExpression</i> . <i>Name</i>
        <i>TernaryExpression</i> <i>ArrayIndexes</i></pre>
