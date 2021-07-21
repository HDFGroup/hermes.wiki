**Source:** [Model Building in Mathematical Programming, 5th
Edition](https://www.wiley.com/en-us/Model+Building+in+Mathematical+Programming%2C+5th+Edition-p-9781118443330)

## Section 3.2.4

In some applications, the following non-linear objective arises:

```math
\mathrm{Maximize\; (or\; Minimize)}\;\;\;\; \frac{\sum_j a_jx_j}{\sum_j b_jx_j}.
```

Rather surprisingly, the resultant model can be converted into a linear
programming form by the following transformations.

1.  . Replace the expression $`\frac{1}{\sum_j b_jx_j}`$ by a variable $`t`$.
2.  . Represent the products $`x_jt`$ by variables $`w_j`$ The objective
    now becomes $`\mathrm{Maximize}\;\;\;\; \sum_j a_jw_j`$
3.  . Introduce a constraint $`\sum_jb_jw_j=1`$ in order to satisfy
    condition 1. Convert the original constraints of the form
    $`\sum_jd_jx_j < = > e`$ to $`\sum_jd_jw_j - et < = > 0.`$

It must be pointed out that this transformation is only valid if the
denominator $`\sum_j b_jx_j`$ is always of the same sign and non-zero.
If necessary (and it is valid), an extra constraint must be introduced
to ensure this. If $`\sum_j b_jx_j`$ always be negative the directions
of the inequalities in the constraints above must, of course, be
reversed.

Once the transformed model is solved, the values of the $`x_j`$
variables can be found by dividing $`w_j`$ by $`t`$.
