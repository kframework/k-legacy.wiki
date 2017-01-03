```
Definition = Attributes Module*
Module = module Id Sentence* endmodule Attributes
Sentence = imports Id Attributes
    | syntax Id Attributes
    | syntax Id ::= Id(Id,*) Attributes
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]

Pattern = Var
    | Id(Pattern,*)
    | Id(String)
    | \true
    | \false
    | \and(Pattern,Pattern)
    | \or(Pattern,Pattern)
    | \not(Pattern)
    | \implies(Pattern,Pattern)
    | \exists(Var,Pattern)
    | \forall(Var,Pattern)
    | \next(Pattern)
    | \rewrite(Pattern,Pattern)
    | \equal(Pattern,Pattern)
Var = Id:Id
```