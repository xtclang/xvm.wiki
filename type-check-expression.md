## IsExpression and AsExpression

(Work In Progress)

The `.is` and `.as` forms are used to determine if a reference is of a particular type, or to assume (assert) that a reference is of a particular type:

<pre>
    <i>IsExpression</i>:
        <i>PostfixExpression</i> .is ( <i>TypeExpression</i> )

    <i>AsExpression</i>:
        <i>PostfixExpression</i> .as ( <i>TypeExpression</i> )
</pre>

The implicit type of the IsExpression is `Boolean`, and the implicit type of the AsExpression is the type specified by the TypeExpression. For example:

    if (value.is(immutable Object))
        {
        printName(value.as(String));
        }

While IsExpression and AsExpression appear similar in their construction to invocations, they are not.

## SequentialExpression

As with the PrefixExpression, neither `++` nor `--` are an operator in the simple sense, because they incur an effect on an L-Value. In order to apply either of these operators, the compiler requires that the type of that L-Value be `Sequential`, which implies the necessary methods `nextValue()` and `prevValue()`.

Despite appearing to be primitive-type operators, Ecstasy has no primitive type system, and the input and output types of these operators are defined entirely by the types against which the operators execute. Specifically, the type of the expression `a` must have an unambiguously single best operator method (selected by the operator symbol and method name -- or not, as described above). The implicit type of the expression is the return type of the operator method, or in the case of the unary `+` operator, the implicit type of the expression is the implicit type of `a`.

Other than the case of the unary `+` operator, the execution of the expression is an invocation of the selected operator method, against a target reference yielded by the expression `a`; the result of the expression is the return value from the operator method.

The expression short-circuits if `a` short-circuits. 

The expression uses the default left-to-right definite assignment rules:

* The VAS before `a` is the VAS before the expression.
* The VAS after the expression is the VAS after `a`.
