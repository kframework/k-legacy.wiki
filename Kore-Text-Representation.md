```
Definition = Attributes Module*
Module = module ModuleName Sentence* endmodule Attributes
Sentence = imports ModuleName Attributes
    | syntax Sort Attributes                     // SortDeclaration
    | syntax Sort ::= Symbol(Sort,*) Attributes  // SymbolDeclaration
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]
ModuleName = [A-Z][A-Z-]*
Sort = Id
Symbol = [a-z#$@%^_][a-zA-Z0-9_]*

Pattern = Variable
    | Symbol(Pattern,*)  // Application
    | Symbol(String)     // DomainValue
    | \true()
    | \false()
    | \and(Pattern,Pattern)
    | \or(Pattern,Pattern)
    | \not(Pattern)
    | \implies(Pattern,Pattern)
    | \exists(Variable,Pattern)
    | \forall(Variable,Pattern)
    | \next(Pattern)
    | \rewrite(Pattern,Pattern)
    | \equal(Pattern,Pattern)
Variable = Id:Sort

Id = [A-Z][a-zA-Z]*
```

In the above grammar, `X,*` means a (possibly empty) list of `X`s separated by comma(`,`).