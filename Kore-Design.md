# The new Kore

We have more or less agreed on a design for Kore. Here's the syntax:

    KLabel ::= <label constants>
    KToken ::= #token(String,String) | #label(KLabel)
    KItem ::= KToken | KLabel(KList)
    KList ::= List{K}{,}{.KList}
    K ::= List{KItem}{~>}{.K}

The biggest change is that atomic values like tokens are now subsorted into `KItem` rather into `KLabel` (and then applied to an empty list).

Functions are now only allowed to take and return values falling under `K`, anything that appears to pass around a `KLabel` actually passes the label wrapped under #label. A rule matching a variable `V:KLabel` on the left hand side will instead match `#label(V:KLabel)`. Note that only terms of syntactic sort `KLabel` can occur here, so such a pattern is either a constant label or a variable, and it should be easy to handle.

To support user code that uses a `KLabel` function in the argument position, we'll use `#apply` as the label of a function taking a wrapped label and a wrapped `KList` of additional arguments.

`KList`s will be made into `KItem` by putting them under the label `#klist`. Anything that passes or returns `KList`s can be written in `K` in terms of that wrapping, so we think we might remove support for `KList`s entirely.

## Two design options

If matching on `#label` turns out to be a problem, we could add a construct `KLabel ::= #fromKToken(KToken)` which is a right inverse of `#label`.

To continue supporting `KList` arguments and results in K definitions, we could either have Kore translation assume the existence of additional functions for operating on wrapped `KList`s, like an `#append`, or perhaps extend the grammar with an operation for splicing a wrapped list into the surrounding list.