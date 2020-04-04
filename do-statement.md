The `do` statement is very similar to the `while` statement, except that it always executes its body (the statement block) at least one time.

Execution of the `do` statement begins with the execution of the body. After the execution of the body, the `do` statement evaluates the ConditionList, which controls whether the loop will be repeated. If the ConditionList evaluates to `True`, then the `do` statement executes from the beginning (it loops); otherwise, if the ConditionList evaluates to `False` or short-circuits, then the `do` statement completes.

Execution of a `break` statement that applies to the `do` statement causes the `do` statement to complete.

Execution of a `continue` statement that applies to the `do` statement causes the `do` statement to advance its execution to the ConditionList.

Like the `while` statement, a `do` statement labeled by a LabeledStatement provides two read-only label variables that expose the state of the loop:

| Name  | Type  | Description |
|---|---|---|
| `first` | `Boolean` | `True` iff this is the first iteration of the loop |
| `count` | `Int` | The count of completed iterations of the loop |

These label variables are explicitly name-scoped using the label name; for example:

    PrintNames:
    while (String name := nameIterator.next())
        {
        if (!PrintNames.first)
            {
            console.print(", ");
            }
        console.print(name);
        }

The ConditionList is reachable if the `while` statement is reachable; the ConditionList completes if it is reachable and the expression completes or short-circuits. The statement block is reachable if the ConditionList expression completes (i.e. if the ConditionList can complete without the expression short-circuiting) and the value of the ConditionList is not the constant `False`. The `while` statement completes if the ConditionList completes and is not the constant `True`, or if a `break` statement that applies to the `while` statement is reachable.

Definite assignment rules:

* The VAS before the ConditionList is the VAS before the `while` statement.
* The VAS before the statement block is the VAS<sub>T</sub> after the ConditionList.
* If the ConditionList can short-circuit, then the VAS at each possible point of short-circuiting is joined with the VAS<sub>F</sub> after the ConditionList.
* The VAS after the `while` statement is the VAS after the statement block joined with the VAS<sub>F</sub> after the ConditionList.

The `while` statement provides a local variable scope for any declarations in the ConditionList; that scope exists to the end of the `while` statement, which is to say that the statement block is nested within that scope. The statement block naturally provides a local variable scope, because it is a statement block.

<pre>    <i>WhileStatement</i>:
        while ( <i>ConditionList</i> ) <i>StatementBlock</i>
        </pre>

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

<pre>    <i>OptionalDeclarationList</i>
        <i>OptionalDeclaration</i>
        <i>OptionalDeclarationList</i> , <i>OptionalDeclaration</i>
    <i>OptionalDeclaration</i>
        <i>Assignable</i>
        <i>VariableTypeExpression</i> <i>Name</i>
    <i>VariableTypeExpression</i>
        val
        var
        <i>TypeExpression</i>
    <i>Assignable</i>
        <i>Name</i>
        <i>TernaryExpression</i> . <i>Name</i>
        <i>TernaryExpression</i> <i>ArrayIndexes</i></pre>


