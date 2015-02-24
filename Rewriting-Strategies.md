(proposal)

Rewriting strategies provide a way to restrict the execution of a rewrite system to particular paths. There are several possible approaches implemented in various systems, more notably ELAN, Maude, and Stratego. 

The approach proposed for K is different in the sense that it encodes the rewriting strategies entirely in the rewriting system itself. K's configuration abstraction mechanism makes this both possible and practical. We believe this approach is powerful enough to express very various uses of a rewrite system, from execution, including symbolic execution, to search, to debugging.

 So, for a very simple program, the configuration might look like this at the start of the execution:
```
<t>
 <k> a + b </k>
 <env> a -> 1, b-> 2 </env>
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

The way this semantics is currently is executed by K is to simply execute any rule that could possibly apply in any order repeatedly, or, for optimization, hardwire (in Java) that certain rules must apply before others (e.g., all heating before the evaluation rule followed by all the cooling rule). This makes the system hard to change when we want a slightly different behavior, or want to customize the current behavior.

The core idea of the proposal approach is to implement the rewrite strategy directly in K, and make it behave just like any other K semantic. The rewrite strategy for a particular program lives in a specially-designated top-level cell called `<s>`, which is added the the regular program configuration.

In the proposal approach, this program above starts with the following configuration:
```
<t>
 <k> a + b </k>
 <env> a -> 1, b-> 2 </env>
 <s> ((heat1 | heat2)* ; eval ; (cool1 | cool2)*)* <s>
</t>
```

No point in describe in words what the operators above do as their syntax and semantics is also given in K. I'm giving here my view for execution strategies but others can devise their completely different approaches.
```
// State is a hardwired sort (one of very few) representing a state of the system
syntax State 

// My strategy semantics has two main sorts: Value and Strategy
syntax Value ::= Result | App
syntax Result ::= ... set of State ...
syntax App ::= Strategy "(" State ")"
syntax Strategy // which is essentially a function from a State to a Value

syntax Strategy ::= Rule
syntax Strategy ::= Strategy "|" Strategy
syntax Strategy ::= Strategy "*"
syntax Strategy ::= Strategy ";" Strategy

syntax Value ::= Value "|" Value
syntax Strategy ::= Strategy "*"
syntax Strategy ::= Strategy ";" Strategy

rule <s> (A | B)(T) => A(T) ~> [] | B(T) </s> when !isStrategyResult(A)
rule <s> A | B => B ~> A | [] </s> when !isStrategyResult(B) /\ isEmptySet(A)
rule <s> A | B => A </s> when isStrategyResult(A) /\ !isEmptySet(A)
rule <s> A | B => setUnion(A, B) </s> when isStrategyResult(A) /\ isStrategyResult(B)
rule <s> A* => A | A* </s>
rule <s> A ; B => A ~> [] ; B </s> when !isStrategyResult(A)
rule <s> A ~> [] ; B => A ; B </s> when isStrategyResult(A)
rule <s> A ; B => B </s> when isStrategyResult(A)
```


I've intentionally overlooked some details about how the initial strategy is generated, but we can easily assume we have ways to select particular rules for execution, e.g. `tag(heat) reduce |` would generate an `|` of all the rules tagged with `heat`.