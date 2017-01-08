```
Definition = Attributes Module*
Module = module ModuleName Sentence* endmodule Attributes
Sentence = imports ModuleName Attributes
    | syntax Sort Attributes                     // SortDeclaration
    | syntax Sort ::= Symbol(Sort,*) Attributes  // SymbolDeclaration
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]
ModuleName = IdUpper
Sort = IdUpper
Symbol = IdLower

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
Variable = IdUpper:Sort

IdUpper = [A-Z][.]*     // start with upper-case letters
IdLower = [^A-Z#\\][.]* // start with lower-case letters or special symbols ('$', '@', ...) except '#' and '\'
```

In the above grammar, `X,*` means a (possibly empty) list of `X`s separated by comma(`,`).