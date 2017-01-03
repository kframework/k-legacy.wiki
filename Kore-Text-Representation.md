```
Definition = Module*
Module = module Id Sentence* endmodule Attr
Sentence = syntax Id Attr
    | syntax Id ::= Id(Id,*) Attr
    | rule Pattern Attr
    | axiom Pattern Attr
    | imports Id Attr
Attr = [ Pattern,* ]

Pattern = Var | String | \true | \false
    | Id(Pattern,*)
    | \and(Pattern,Pattern) | \or(Pattern,Pattern) | \not(Pattern)
    | \implies(Pattern,Pattern) | \rewrite(Pattern,Pattern) | \equal(Pattern,Pattern)
    | \exists(Var,Pattern) | \forall(Var,Pattern)
    | \next(Pattern)
Var = Id:Id
```