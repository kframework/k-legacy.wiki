```
Definition = Module*
Module = module Id Sentence* endmodule Attr?
Sentence = syntax Id ::= Id(Id,*) Attr?
    | rule Pattern Attr?
    | axiom Pattern Attr?
    | imports Id Attr?
Attr = [ Pattern,* ]

Pattern = Var | String | true | false
    | Id(Pattern,*)
    | Pattern /\ Pattern | Pattern \/ Pattern | \neg Pattern
    | Pattern -> Pattern | Pattern => Pattern | Pattern = Pattern
    | \exists Var . Pattern | \forall Var . Pattern
    | \next Pattern
    | ( Pattern )
Var = Id | Id:Id
```