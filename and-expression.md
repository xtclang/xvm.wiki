The logical “and” expression is a well-known expression form:

    a && b

The type of the expressions `a` and `b` must both be `Boolean`. The implicit type of the expression is `Boolean`.

If the expression `a` yields `False`, then the expression yields `False`<sup><a href="#1">[1]</a></sup>. If the expression `a` yields `True`, then the expression yields the result of the expression `b`.

The expression short-circuits if either expression `a` or `b` short-circuits. 

Definite assignment rules:
* The VAS before `a` is the VAS before the expression.
* The VAS before `b` is the VAS<sub>T</sub> after `a`.
* The VAS after the expression is the join of the VAS<sub>F</sub> after `a` and the VAS after `b`.
* The VAS<sub>T</sub> after the expression is the VAS<sub>T</sub> after `b`.
* The VAS<sub>F</sub> after the expression is the join of the VAS<sub>F</sub> after `a` and the VAS<sub>F</sub> after `b`.

The AndExpression groups to the left, so `a && b && c` is treated as `(a && b) && c`:

<pre>
    <i>AndExpression</i>:
        <i><a href="./equality-expression">EqualityExpression</a></i>
        <i>AndExpression</i> && <i>EqualityExpression</</i>
</pre>    

***

###### [1]
This is often referred to as "short-circuit logic", but that term is not used here, in order to avoid confusion with the Ecstasy concept of short-circuiting expressions.[↩](#)
