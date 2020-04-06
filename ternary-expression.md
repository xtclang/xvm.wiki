A ternary expression is a well-known short-hand form of an “if statement”, but in the form of an expression:

    a ? b : c

The type of the expression `a` must be `Boolean`. The implicit type of the expression is the bi-implicit type of the type of expression `b` and the type of expression `c`.

If the expression `a` yields `True`, then the expression yields the result of the expression `b`. If the expression `a` yields `False` or short-circuits, then the expression yields the result of the expression `c`.

The expression short-circuits if either expression `b` or expression `c` short-circuits.

Definite assignment rules:

* The VAS before `a` is the VAS before the expression.
* The VAS before `b` is the VAS<sub>T</sub> after `a`.
* The VAS before `c` is the VAS<sub>F</sub> after `a` joined with the VAS from each short-circuiting point in `a`.
* The VAS after the expression is the join of the VAS after `b` and the VAS after `c`.
* If the type of the expression is `Boolean`, then:
* * The VAS<sub>T</sub> after the expression is the join of the VAS<sub>T</sub> after `b` and the VAS<sub>T</sub> after `c`.
* * The VAS<sub>F</sub> after the expression is the join of the VAS<sub>F</sub> after `b` and the VAS<sub>F</sub> after `c`.

<pre>
    <i>TernaryExpression</i>:
        <i><a href="./elvis-expression">ElvisExpression</a></i>
        <i>ElvisExpression</i> <i>Whitespace</i> ? <i>ElvisExpression</i> : <i>TernaryExpression</i>
</pre>    

Note the unusual requirement for whitespace before the `?` operator, which differentiates this form of expression from the NotNullExpression.
