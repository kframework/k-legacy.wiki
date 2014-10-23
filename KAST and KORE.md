__Grigore: This page is for developers and it is under heavy development.  I (Grigore) will send a message to the k-list when done.__

# Overview

KAST and KORE are *K-complete* fragments of K, that is, they are subsets of the K
language which are powerful enough to represent any K definition without any loss.
Intuitively, KAST and KORE represent, respectively, the largest and the smallest
K-complete fragments of K in which the user-defined syntax appears in abstract
(i.e., labelled) form in sentences.

When writing KAST definitions, users only have to replace concrete user-defined
syntax into K abstract syntax, e.g., to write

    `if(_)_else_`(B,S1,S2)

instead of

    if (B) S1 else S2

The advantage of KAST is that a generic K parser can parse the entire definition
in one pass, without having to also go through the expensive step of generating
parsers for the user-defined syntax and merging them with the generic K parser.

When writing KORE definitions, users have to additionally limit themselves to
a subset of the generic K syntax, e.g., to write

    syntax Sort ::= Production1
    syntax Sort ::= Production2

instead of

    syntax Sort ::= Production1
                  | Production2

The additional advantage of KORE is that each of its syntactic constructs
corresponds to precisely one K API construct, so KORE is the K fragment
that the K tools operate on; also, users can write K definitions directly
using the K API, which corresponds to writing KORE definitions but without
bothering with its textual variant.

#KAST

__Grigore: KAST as a fragment of K is not very interesting anymore.  We may even remove
it and reuse the "KAST" word/concept for the K Labeled notation, as a shorthand
for "K AST".__

#KORE

The syntax of KORE, defined using K, can be found [HERE](https://github.com/kframework/k/blob/kast-in-K/samples/kast/kore.k).
__(Grigore: change this link after we merge)__
KORE defines a core subset of K and KAST, with the property that any KAST
definition, and thus any K definition, can be mechanically translated to a
definition using only this minimal subset.
An additional property of KORE is that we do not want to lose anything from
the original definition.
For example, we do not want to lose the capability to pretty-print terms
based on the original syntax, or the capability to report error messages
referring to constructs in the original definition.

We designed KORE based on the following three requirements:

1. KORE is a fragment of K, that is, any KORE definition is also a K definition

2. Any K definition can be easily translated to KORE (linearly, both in time and space)

3. It is minimal with the properties above

// Everything is Meta- at this level, so I dropped the Meta everywhere

// Known issue: The attributes do not yet parse as K terms

// Recall that in KORE productions must have one of the attributes klabel, token, bracket
