```
Definition = Attributes Module*
Module = module Id Sentence* endmodule Attributes
Sentence = imports Id Attributes
    | syntax Id Attributes               // SortDeclaration
    | syntax Id ::= Id(Id,*) Attributes  // SymbolDeclaration
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]

Pattern = Variable
    | Id(Pattern,*)  // Application
    | Id(String)     // DomainValue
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