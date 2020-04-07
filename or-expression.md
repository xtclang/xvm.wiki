The logical “or” expression is a well-known expression form:

    a || b

Additionally, an exclusive-or (xor) expression with the `^^` operator shares the same operator precedence level:

    a ^^ b

The type of the expressions `a` and `b` must both be `Boolean`. The implicit type of the expression is `Boolean`.

For the `||` operator: If the expression `a` yields `True`, then the expression yields `True`, and the expression for `b` is not evaluated<sup><a href="#1">[1]</a></sup>. Otherwise, if the expression `a` yields `False`, then the expression yields the result of the expression `b`.

For the `^^` operator: Both the expression `a` and `b` are evaluated. If the two yielded values are the same, then the expression yields `False`; otherwise the expression yields `True`.

The expression short-circuits if either expression `a` or `b` short-circuits. 

Definite assignment rules for the `||` operator:
* The VAS before `a` is the VAS before the expression.
* The VAS before `b` is the VAS<sub>F</sub> after `a`.
* The VAS after the expression is the join of the VAS<sub>T</sub> after `a` and the VAS after `b`.
* The VAS<sub>T</sub> after the expression is the join of the VAS<sub>T</sub> after `a` and the VAS<sub>T</sub> after `b`.
* The VAS<sub>F</sub> after the expression is the VAS<sub>F</sub> after `b`.

Definite assignment rules for the `^^` operator:
* The VAS before `a` is the VAS before the expression.
* The VAS before `b` is the VAS after `a`.
* The VAS after the expression is the VAS after `b`.

The OrExpression groups to the left, so `a || b || c` is treated as `(a || b) || c`.

<pre>
    <i>OrExpression</i>:
        <i><a href="./and-expression">AndExpression</a></i>
        <i>OrExpression</i> || <i>AndExpression</i>
        <i>OrExpression</i> ^^ <i>AndExpression</i>
</pre>    

***

###### [1]
This is often referred to as "short-circuit logic", but that term is not used here, in order to avoid confusion with the Ecstasy concept of short-circuiting expressions.[↩](#)