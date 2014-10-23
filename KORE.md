__This page is for developers and it is under heavy development.  I (Grigore) will send a message to the k-list when done.__

The syntax of KORE, defined using K, can be found [HERE](https://github.com/kframework/k/blob/kast-in-K/samples/kast/kore.k).
__(Note: change this link after we merge)__
KORE defines a core subset of K and KAST, with the property that any KAST
definition, and thus any K definition, can be mechanically translated to a
definition using only this minimal subset.
An additional property of KORE is that we do not want to lose anything from
the original definition.
For example, we do not want to lose the capability to pretty-print terms
based on the original syntax, or the capability to report error messages
referring to constructs in the original definition.

We selected this core of K based on the following two criteria:

(1) We want to support everything that KORE contains

(2) Everything we support can be easily expressed in KORE

(3) It is minimal with properties (1) and (2)

// Everything is Meta- at this level, so I dropped the Meta everywhere

// Known issue: The attributes do not yet parse as K terms

// Recall that in KORE productions must have one of the attributes klabel, token, bracket
