__Grigore: This page is for developers and it is under heavy development.  I (Grigore) will send a message to the k-list when done.__

# Overview

KAST, abbreviating *K abstract syntax tree* or *K AST*, is a generic, abstract
syntax notation for the user-defined concrete syntax in K sentences.
When writing sentences using KAST, users have to replace concrete
language syntax, for example

    if (B) S1 else S2

with syntax in labelled form, for example

    `if(_)_else_`(B,S1,S2)

KAST serves two major purposes:
(1) it serves as an escape mechanism helping users avoid parsing ambiguities in sentences; and
(2) it can be parsed using a generic K parser in one pass, without having to also go through
the expensive step of generating parsers for the user-defined syntax and merging them with
the generic K parser.

KORE is a minimal fragment of K which is powerful enough to represent any K
definition without any loss.
KORE essentially does two thinks:
(1) it uses KAST for user-defined syntax; and
(2) it desugars K's derived syntax; for example, in KORE we write

    syntax Sort ::= Production1
    syntax Sort ::= Production2

instead of

    syntax Sort ::= Production1
                  | Production2

Each of KORE's syntactic constructs corresponds to precisely one K API construct,
so KORE is the K fragment that the K tools operate on.
Moreover, users can develop K definitions directly in Java using the K API, which
corresponds to writing KORE definitions but without bothering with its textual variant.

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

