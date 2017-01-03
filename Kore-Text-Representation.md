```
Definition = Attributes Module*
Module = module Id Sentence* endmodule Attributes
Sentence = imports Id Attributes
    | syntax Id Attributes
    | syntax Id ::= Id(Id,*) Attributes
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]

Pattern = Variable
    | Id(Pattern,*)
    | Id(String)
    | \true
    | \false
    | \and(Pattern,Pattern)
    | \or(Pattern,Pattern)
    | \not(Pattern)
    | \implies(Pattern,Pattern)
    | \exists(Variable,Pattern)
    | \forall(Variable,Pattern)
    | \next(Pattern)
    | \rewrite(Pattern,Pattern)
    | \equal(Pattern,Pattern)
Variable = Id:Id
```