```
Definition = Attributes Module*
Module = module ModuleName Sentence* endmodule Attributes
Sentence = import ModuleName Attributes
    | syntax Sort Attributes                     // SortDeclaration
    | syntax Sort ::= Symbol(Sort,*) Attributes  // SymbolDeclaration
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]
ModuleName = [A-Z][A-Z-]*
Sort = Name
Symbol = [a-z@#$%^_][a-zA-Z0-9.@#$%^_]* | ` [^`]* `
Name = [A-Z][a-zA-Z@-]* | ` [^`]* `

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
Variable = Name:Sort
```

In the above grammar, `X,*` means a (possibly empty) list of `X`s separated by comma(`,`).

Alternatives:
```
Sort = Name = Symbol = [a-zA-Z0-9.@#$%^_-]+ | ` [^`]* `
```