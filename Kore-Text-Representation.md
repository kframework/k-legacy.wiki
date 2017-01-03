```
Definition = Module*
Module = module Id Sentence* endmodule Attr
Sentence = imports Id Attr
    | syntax Id Attr
    | syntax Id ::= Id(Id,*) Attr
    | rule Pattern Attr
    | axiom Pattern Attr
Attr = [ Pattern,* ]

Pattern = Var | String
    | Id(Pattern,*)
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