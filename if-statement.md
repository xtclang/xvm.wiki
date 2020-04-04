An `if` statement is a _conditional_ statement; a conditional statement allows some portion of code to be executed depending on a particular condition. Specifically, an `if` statement allows the conditional execution of a block of code, zero or one times, with an optional alternative block of code (or another `if` statement) to execute if and only if the first block of code is _not_ executed.

The execution of an `if` statement begins with the evaluation of the IfCondition, which yields a `Boolean` value, and that value controls whether the body of the statement will be executed:

* The IfCondition can be an expression. In this case, the expression must yield at least one value, and the first value must be of type `Boolean`, which will be used as the result of the IfCondition. Any additional values are silently discarded.
* Alternatively, the IfCondition can use a MultipleOptionalDeclaration, which defines one or more assignments that result from an expression. The expression must yield at least two values, and the first value must be of type `Boolean`, which will be used as the result of the IfCondition.
* In either case, if the IfCondition expression short-circuits, then `False` will be used as the result of the IfCondition.

This simple example illustrates several of the possibilities discussed above, and uses a simple `Boolean` expression for each of the two IfConditions in the two `if` statements:

    @Inject Console console;
    if (hot)
        {
        console.println("This porridge is too hot!");
        }
    else if (cold)
        {
        console.println("This porridge is too cold!");
        }
    else
        {
        console.println("This porridge is just right.");
        }

The MultipleOptionalDeclaration is used when the expression yields values that are also necessary within the body of the `if` statement, as in this example, where the `Boolean` value yielded from an `Iterator.next()` call is consumed by (becomes the result of) the IfCondition, and the `String` value yielded from that same call is assigned to a new variable named “`s`”, which can then be used in the “then” body of the `if` statement, but is not assigned in the `else` body of the `if` statement:

    void printNext(Iterator<String> iter)
        {
        @Inject Console console;
        if (String s := iter.next())
            {
            console.println($"next string={s}");
            }
        else
            {
            console.println("iterator is empty");
            }
        }

The MultipleOptionalDeclaration construct is quite flexible. Assume an interface `FooBar` and two variables `fb1` and `fb2` of that type, where `fb2` is also `Nullable`:

    interface FooBar
        {
        (Boolean, String, Int, Int) foo();
        conditional (String, Int, Int) bar();
        }

    FooBar  fb1;
    FooBar? fb2;

The method `foo()` always returns four values, but the method `bar()` may return four values or a single `False` value, because it declares a _conditional return_. In both cases, the first value is of type `Boolean`, and so can be used in an `if` statement:

    if (fb1.foo())
        {
        // ...
        }

    if (fb1.bar())
        {
        // ...
        }

Furthermore, since each declares a total of four return values, the MultipleOptionalDeclaration allows up to three assignments from each:

    if (String s, Int x, Int y := fb1.foo())
        {
        console.println($"foo()=True, s={s}, x={x}, y={y}");
        }
    else
        {
        console.println($"foo()=False, s={s}, x={x}, y={y}");
        }

But in the case of a conditional return from `bar()`, the `else` clause does not have access to any of the return values beyond the first `Boolean`:

    if (String s, Int x, Int y : fb1.bar())
        {
        console.println($"bar()=True, s={s}, x={x}, y={y}");
        }
    else
        {
        // the following line will not compile, because bar() has
        // a conditional return, and it returned False, so the
        // variables s, x, and y are not definitely assigned:
        //   console.println($"bar()=False, s={s}, x={x}, y={y}");

        console.println("bar()=False");
        }

Lastly, a short-circuiting expression will yield the same control flow as a `False` value for the IfCondition, so if the IfCondition can short-circuit, then the assignments implied by the MultipleOptionalDeclaration cannot be assumed to have occurred before the `else` clause:

    if (String s, Int x, Int y := fb2?.foo())
        {
        console.println($"foo()=True, s={s}, x={x}, y={y}");
        }
    else
        {
        // the following line will not compile, because "fb2?"
        // is a short-circuiting expression, so the variables
        // s, x, and y are not definitely assigned:
        //   console.println($"foo()=False, s={s}, x={x}, y={y}");

        console.println("foo()=False");
        }

The IfCondition construction is also used in the `while` statement and the `do` statement.

The IfCondition is reachable if the `if` statement is reachable; the IfCondition completes if it is reachable and the expression completes or short-circuits. The “then” statement block is reachable if the IfCondition completes and the value of the IfCondition is not the constant `False`. The `else` clause is reachable if the IfCondition completes, and the value of the IfCondition is not the constant `True`; in the case that the `else` clause is not present, then the `else` clause is assumed to be reachable and assumed to complete if an `else` clause with an empty statement block would be reachable and would complete. The `if` statement completes if the “then” statement block completes or if the `else` clause completes.
If either the “then” statement block or the `else` clause (if present) is unreachable because the IfCondition is the constant value `False` or `True`, that unreachability is not considered to be an error. For example:

    if (False)
        {
        // this code is unreachable, which would normally be a
        // compile-time error, but in order to preserve historical
        // anachronisms, this unreachable code is permitted
        foo();
        }

Definite assignment rules:
* The VAS before the IfCondition is the VAS before the `if` statement.
* The VAS before the “then” statement block is the VAST after the IfCondition.
* If the IfCondition can short-circuit, then the VAS at each possible point of short-circuiting is joined with the VASF after the IfCondition before it is provided to the `else` clause.
* The VAS before the `else` clause is the VASF after the IfCondition.
* In the case that the `else` clause is not present, then the VAS after the `else` clause is the VAS before the `else` clause.
* The VAS after the `if` statement is the VAS after the “then” statement block joined with the VAS after the `else` clause.

The `if` statement provides a local variable scope for any declarations in the IfCondition; that scope exists to the end of the `if` statement, which is to say that both the “then” statement block and the `else` clause are nested within that scope. The “then” statement block and the optional `else` statement block each naturally provide a local variable scope, because they are statement blocks.

<pre>    <i>IfStatement</i>:
        if ( <i>IfCondition</i> ) <i>StatementBlock</i> <i>ElseStatement</i><sub>opt</sub>
    <i>ElseStatement</i>:
        else <i>IfStatement</i>
        else <i>StatementBlock</i>
    <i>IfCondition</i>:
        <i>Expression</i>
        <i>MultipleOptionalDeclaration</i> : <i>Expression</i>
    <i>MultipleOptionalDeclaration</i>:
        <i>SingleOptionalDeclaration</i>
        <i>MultipleOptionalDeclaration</i> , <i>SingleOptionalDeclaration</i>
    <i>SingleOptionalDeclaration</i>:
        <i>Assignable</i>
        <i>VariableTypeExpression</i> <i>Name</i>
    <i>Assignable</i>:
        <i>Name</i>
        <i>Expression</i> . <i>Name</i>
        <i>Expression</i> <i>ArrayIndexes</i>
    <i>VariableTypeExpression</i>:
        val
        var
        <i>TypeExpression</i></pre>
