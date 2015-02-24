(proposal)

Rewriting strategies provide a way to restrict the execution of a rewrite system to particular paths. There are several possible approaches implemented in various systems, more notably ELAN, Maude, and Stratego. 

The approach proposed for K is different in the sense that it encodes the rewriting strategies entirely in the rewriting system itself. K's configuration abstraction mechanism makes this both possible and practical. We believe this approach is powerful enough to express very various uses of a rewrite system, from execution, including symbolic execution, to search, to debugging.

The core idea is that the rewriting strategy is defined in K and behaves just like any other K semantic. The rewrite strategy for a particular program lives in a specially-designated top-level cell called `<S>`, which is added the the regular program configuration. So, for a very simple program, the configuration might look like this at the start of the execution:
```
<t>
 <k> a + b </k>
 <env> a -> 1, b-> 2 </env>
 <s> repeat(or(...)) </s>
</t>
```
Let's assume our start rewrite system has the following rules:
```
rule heat1: A + B => A ~> [] + B when !isResult(A)
rule heat2: A + B => B -> A + [] when !isResult(B)
rule cool1: A ~> [] + B ~> A + B when isResult(A)
rule cool1: B ~> A + [] ~> A + B when isResult(B)
rule eval: A + B => A +Int B when isResult(A) /\ isResult(B)
```

