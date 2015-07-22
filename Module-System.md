This page will eventually explain the K module system.
The theoretical foundations are based on categorical pushouts and colimits, and are explained to some extent in these two papers:

* [Abstract Semantics for K Module Composition](http://dx.doi.org/10.1016/j.entcs.2014.05.007)
* [Composing Hidden Information Modules over Inclusive Institutions](http://dx.doi.org/10.1007/978-3-540-39993-3_7)

K does not provide parametric modules, or support for hiding, or renaming yet, but it will eventually.

### M1 + M2: The Pushout of M1 and M2

Like in many other languages that are serious about their module system, such as OBJ, Maude, ML, SpecWare, etc., the main categorical operation that models K's intended module semantics below is that of a [pushout](https://en.wikipedia.org/wiki/Pushout_(category_theory)), or more generally that of a [colimit](https://en.wikipedia.org/wiki/Limit_(category_theory)).
Intuitively, a pushout tells us how to merge two objects (in our case modules) that share some common parts in a consistent and minimal way: given two morphisms `f : Z -> X` and `g : Z -> X`, their pushout consists of an object `P` and two morphisms `i1 : X -> P` and `i2 : Y -> P` for which the following diagram [commutes](https://en.wikipedia.org/wiki/Commutative_diagram):

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Categorical_pushout.svg/125px-Categorical_pushout.svg.png)

Moreover, the pushout `(P, i1, i2)` must be minimal, or [universal](https://en.wikipedia.org/wiki/Universal_property), with respect to this diagram.
That is, for any other such set `(Q, j1, j2)` for which the following diagram commutes, there must exist a unique `u : P -> Q` also making the diagram commute:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Categorical_pushout_%28expanded%29.svg/225px-Categorical_pushout_%28expanded%29.svg.png)

As with all universal constructions, the pushout, if it exists, is unique up to a unique [isomorphism](https://en.wikipedia.org/wiki/Isomorphism).

In our case of K, the pushout concept above gets materialized as follows.
Consider modules `Z`, `X`, `Y`, such that `Z` is imported by both `X` and `Y`, that is,
```
module X
  import Z
...
endmodule
```
and
```
module Y
  import Z
...
endmodule
```
As shown in the [pushout Wikipedia page](https://en.wikipedia.org/wiki/Pushout_(category_theory)), in general we can also rename symbols (i.e., sorts and operations (or K labels)) in `Z` as we import them in `X` and `Y`, but for simplicity assume ordinary inclusion of `Z` in `X` and `Y`.
Now suppose that we want to aggregate `X` and `Y` in a module `P`, that is,
```
module P
  import X
  import Y
endmodule
```
The module expression `X + Y` can also be used when building the module `P` on the fly and its particular name is not needed; for example, when parsing (`#parse(X+Y, "string")`).
The semantics of `P` above is then the *pushout* of the inclusions `Z -> X` and `Z -> Y`.
Without going into category theory, this pushout can be constructed algorithmically as follows:

* Each symbol (Sort or KLabel) `z` in `Z` will be referred to as `z@Z` (we have not fully agreed on using the `@` notation for this, so this is still open) everywhere in `Z`, `X`, `Y`, and `P`
* Each symbol `x` in `X` but not in `Z` will be referred to as `x@X` in both `X` and `P`
* Each symbol `y` in `Y` but not in `Z` will be referred to as `y@Y` in both `Y` and `P`
* In case the same symbol `s` happens to be in both `X` and `Y` but not in `Z`, then in `P` we refer to the two as `s@X` and `s@Y`, respectively.

In other words, all symbols are fully qualified with their defining modules, meaning that symbols introduced in distinct modules will be distinct symbols.
This applies to both sorts and operations (or K labels).
Note that, by design, we disallow re-declaring a symbol `Sym` in a module `M2` that imports a module `M1` which already declares `Sym`.
The K team believes that this additional generality is not worth the complexity that it would add to the module system.
Also, practical experience with using K to define many languages tells us that it is critical to be fully aware of all the symbols that one imports, so one is not expected to override an imported symbol "by mistake".

The above was discussed in terms of pushouts only for simplicity, which involves only three modules, but in practice we have complex graphs of module imports.
Their semantics becomes in this case the [colimt](https://en.wikipedia.org/wiki/Limit_(category_theory)) of the graph, which can be algorithmically computed either as a sequence of pushouts, like OBJ and Maude do, or directly as SpecWare does.

### KORE versus Frontend

All symbols will be fully qualified in KORE with the module in which they were introduced.
Here is another example, to consolidate the concept.
If module `M1` introduces symbol (sort or KLabel) `Sym` for the first time, and then modules `M2` and `M3` both import `M1` and add more stuff to `Sym`, and then module `M4` imports `M2` and `M3` and does more with `Sym`, then in all these 4 modules, in KORE, `Sym` will actually be `Sym@M1`.
On the other hand, if there is no `M1` but only `M2` and `M3` each introducing their own symbol `Sym` and `M4` imports both `M2` and `M3`, then `M2` will refer to its `Sym` as `Sym@M2`, `M3` will refer to its `Sym` as `Sym@M3`, and `M4` will refer to the two *distinct* `Sym` symbols as `Sym@M2` and `Sym@M3`, respectively.
This is, again, valid for KORE definitions.
So in KORE definitions each symbol name will already tell you where the symbol was declared!
So one less API method needed.

In the Full K frontend, things will be a bit more complicated, because we want users to just write the symbol name `Sym` and have the frontend infer the module that it is coming from.
That is, the fronend will attempt to infer a unique module `M` so that `Sym@M` makes sense, and if not possible, it will issue an error or a warning.
Of course, users will also be given the option to qualify symbols with module names in order to disambiguate.
For example, if they write `Sym@M` then the frontend will start searching for `Sym` starting with module `M`, and if module `M0` is found unambiguously to have defined symbol `Sym`, then `Sym@M` will be replaced with `Sym@M0` in the generated KORE.

Due to its parsing capabilities, K allows us to go one step further.
Specifically, we can tag *any K string* with a module, for example `KStr@Module`, which tells K to parse `KStr` using `Module`.
Then the above situations where symbols are tagged with their defining module fall as a special case of this general notation, where `KStr` is `Sym`.
Before we can discuss this notation in its full generality, we first need to discuss how to extend a module syntax with K syntax in order to parse terms that use combined syntax.

### M*: The Klosure of Module M

A K module allows users to define syntax that can be used to parse not only programs to be analyzed, but also terms that combine the user-defined syntax with K syntax.
These are needed to state a configuration pattern that one wants to reach in some `krun` commands, and also
in K rules.
Indeed, the K rules allow us to mix user-defined syntax with K syntax, such as in this rule giving the semantics of assignment in IMP:
```
    rule <k> X:Id = I:Int; => . ...</k>  <state>... X |-> `_ => I` ...</state>
```
The assignment in the `<k/>` cell `_=_;` and the binding in the `<state/>` cell `_|->_` use concrete user-defined syntax, but everything else is K-specific syntax: the sorted variables `X:Id` and `I:Int`, the ellipses `...`, the rewrite symbol `=>`, the `.`, etc.
To parse such terms, the K frontend needs to extend any module `M` with K-specific syntax and disambiguation rules.
This is a rather complex process that we do not describe here.
Here we only introduce the terminology *module klosure* for the operation above, and write it `M*` when applied to module `M`.
Note that, for performance reasons, the K frontend in fact implements several kinds of klosures, each involving only certain extensions of `M` as needed by different situations and command lines, but here we do not distinguish between them.

### Module Algebra

The two module operations above, sum (or pushout, or aggregation, or colimit) and klosure, give us a very simply language to construct modules from other modules.
In the future, we should explore the mathematical laws of this module algebra, such as
```
    M included in M*    (extensive)
    M** = M*   (idempotent)
    M1 included in M2 implies M1* included in M2*   (increasing)
    (M1 + M2)* = (M1* + M2*)*
    ...
```
The first three properties above state that klosure is indeed a [closure operator](https://en.wikipedia.org/wiki/Closure_operator).
For now, assume that this simple module algebra is implemented in the K frontend, that is, that one can write any such module expression over existing modules and the K frontend will provide the resulting module.
Note that for efficiency reasons, K will likely not flatten the module structure internally.

### Kualification

The general notation for module qualification in K is then `KString@ModuleExpression`.
If `KString` is just a symbol (sort of KLabel) and `ModuleExpression` is just a module name, then we obtain the basic symbol qualification notation explained above, which will be fully applied when translating to KORE, so that KORE definitions will never need to search for a symbol.
But the notation is a lot more general.
For example, the following are all possible now (K brackets are not needed everywhere below, but we write them to avoid any ambiguity or distractions due to ambiguities):
```
1@INT                      = token 1 of INT
`1+2`@INT                  = expression 1+2 to be parsed in INT
`1 ~> []+2`@INT*           = the K term 1 ~> []+2 to be parsed in the klosure of INT, INT*
`X+1`@INT*                 = term X+1 parsed with INT* (we cannot parse with INT, because of X)
`_+_`@INT*                 = KLabel _+_ corresponding to INT*'s +  (we can now rename the ugly _+Int_ with _+_)
`_+_`@EXP*                 = KLabel _+_ corresponding to EXP*'s +
`_+_`@INT*(X,1)            = same like the above, but in KAST notation with the KLabel fully desugared
`_+_(X,1)`@INT*            = same like the above, but in KAST notation to be parsed within the INT module
`X+1`:Int                  = runtime cast to sort Int, possibly ambiguous if Int defined in multiple modules
`X+1`:`Int@INT*`           = same like the above, but with Int non-ambiguous
`` `X+1`:Int ``@INT*       = parsing `X+1`:Int  in module INT*
`_+_`@INT*(X:`Int@INT`,`1@INT`) = same like the X+1 above, but in fully desugared KAST notation
```

### Example: Language Translation

With a module system with appropriate kualification, it is possible to easily define language translators in K.
For example, suppose that we want to define a translator from C to Java.
Without kualification, we would have to define a module that imports both C and Java.
Now if C and Java happen to each have a sort named `Exp`, which is quite likely, then we would be in trouble because two syntactic categories meant to be disjoint would get collapsed.
Of course, We do not want to have to modify any of the existing semantics of C or Java in order to define a translator from one to the other.
Thanks to kualification, we can now write something like this:
```
    syntax Exp@Java ::= translate(Exp@C)  [function]
    rule translate(E1+E2) => translate(E1)+translate(E2)
    ...
```
Note that K's sort inferencer allowed us to not write any sorts for the variables `E1` and `E2` above.
The rule above is totally equivalent to the following more kualified one:
```
    rule translate(`E1+E2:Exp`@C*) => `translate(E1:Exp@C)+translate(E2)`@Java
```

### Example: Using Different Syntax for Parsing and Semantics

We learned the hard way that for larger programming languages we need a different and typically less mathematically appealing syntax for parsing than for the semantics.
That's because we want to generate efficient parsers for parsing programs, so that they can handle large programs, while the parsers needed to parse the semantics need not be that efficient, because the rules tend to be small, but need to be able to parse mathematically meaningful structures.
For example, one may want to parse comma-separated lists `Exps` of expressions `Exp` using a grammar where an `Exps` is either empty `""` or a sequence of zero or more `Exp ","` (i.e., an expression followed by comma) followed by an `Exp`.
This syntax allows for an efficient LR(1) parser, but it is mathematically meaningless; indeed, we do not want to give semantics to the syntactic category corresponding to sequences of zero or more `Exp ","`.
Instead, what we want for the semantics is to define `Exps` as an associative list that extends `Exp` and has a visible unit `.Exps`, because this will allow us to write rules performing associative matching on lists of expressions and not having to cover the one-expression list as a special case.
Specifically, we would like to define something like the following:
```
module EXPS-SHARED
  import EXP
endmodule

module EXPS-PARSING  // syntax good for parsing
  import EXPS-SHARED
  syntax Exps ::= ExpsAux  [klabel(wrapperExps)]  // we need an explicit inclusion label
  syntax ExpsAux ::= "" | ExpCommas Exp
  syntax ExpCommas ::= "" | Exp "," ExpCommas
endmodule

module EXPS-SYNTAX  // syntax good for semantics
  import EXPS-SHARED
  syntax Exps ::= Exp | ".Exps" | Exps "," Exps   [assoc, unit(.Exps)]
endmodule

module EXPS-SUGARING
  import EXPS-PARSING
  import EXPS-SYNTAX
  syntax Exps ::= tr(ExpsAux)    [function]
                | tr(ExpCommas)  [function]
  rule wrapper(Ea:ExpsAux) => tr(Ea)  [macro]
  rule tr(`  `:ExpsAux) => .Exps
  rule tr(ECs E) => tr(ECs), E
  rule tr(`  `:ExpCommas) => .Exps
  rule tr(E,ECs) => E,tr(ECs)
endmodule

module LANGUAGE-SHARED
  import EXPS-SHARED
  // shared syntax, say including sort Pgm for programs
  ...
endmodule

module LANGUAGE-PARSING  // all language syntax used for parsing programs
  import LANGUAGE-SHARED + EXPS-PARSING
  ...
endmodule

module LANGUAGE-SYNTAX  // all mathematical syntax used for parsing/giving semantics
  import LANGUAGE-SHARED + EXPS-SYNTAX
  ...
endmodule

module LANGUAGE-SUGARING  // all desired sugaring
  import EXPS-SUGARING + LANGUAGE-PARSING + LANGUAGE-SYNTAX
  ...
endmodule

module LANGUAGE
  import LANGUAGE-SYNTAX  // so only the mathematical syntax is imported
  configuration
    <T>
      <k>
        #rewrite(#parse($PGM, LANGUAGE-PARSING, PGM), LANGUAGE-SUGARING)
      </k>
      <state> .Map </state>
    </T>

  // now we can unambiguously refer to Exps as assoc lists, as we want them to
  // be in the semantics; we will never see Exps from EXP-PARSING here
endmodule
```
The methodology above may look complicated at first sight, but what is
important here is that it is possible to do all the above, and that
happens thanks to the kualification.
We just showed how to define lists above, but the same methodology can be used
for many other parsing problems.
For example, parsing in stages, like in C (first parse `a*b;` as statement, then
decide whether it is `*b` of type if `a` or multiplication based on where `a` is
declared as a typedef or not).
However, since defining lists is quite a common operation, the frontend provides
a very convenient notational sugar for lists.
Instead of doing all the above separation between the syntax for parsing versus
the syntax for semantics, users can simply use the notation `Exps ::= List{Exp,","}`
when defining their expressions:
```
module EXPS
  import EXP
  syntax Exps ::= List{Exp,","}
endmodule

module LANGUAGE-SYNTAX
  import EXPS
  ...
endmodule
```
or even simply define `Exps` directly in LANGUAGE-SYNTAX or in LANGUAGE as
`List{Exp,","}`.
The frontend will automatically generate all the modules above and perform
all the necessary separation of syntax.


### Thoughts on Notation

We currently think of using the notation `Term@Module` for deferring the parsing of `Term` to module
`K[Module]`

We had several whiteboard discussions in the past, but no concrete syntax has been agreed upon.

Since we want things to stay stable for awhile, we have to make a wise choice.  I'd like to hear some
>>> opinions, but please do so asap, because this is holding RV from advancing its NASA
>>> project.  If we do not hear from you then we will choose something that we think makes
>>> sense and move on with it, but note that it will be very hard to change it afterwards.
>>>
>>> There seem to be all sorts of different notations for that in different languages
>>> (https://en.wikipedia.org/wiki/Namespace), for example:
>>> namespace.localname
>>> namespace::localname
>>> namespace/localname
>>> namespace localname
>>> namespace:localname
>>> namespace-localname
>>> So the choice is not obvious.
>>>
>>> Additionally, we have to also blend in smoothly with our other notations in K, for example:
>>> Term:Sort
>>> Term::Sort
>>> X.Y which can parse as "X applied to .K applied to Y"
>>>
>>> Here are the formal requirements :)
>>>
>>> Let localname@namespace be some particular notation (modulo replacing @ with
>>> anything we want, and modulo swapping the namespace and the localname).  Then the
>>> following should parse unambiguously and should make sense to humans, where INT
>>> is a module containing a sort Int with tokens 1, 2, ..., and a binary  infix operation +
>>> (for the sake of the argument, suppose that there is another module EXP that also
>>> defines its own binary infix +):
>>>
>>> 1@INT         = token 1 of INT
>>> `_+_`@INT       = KLabel _+_ corresponding to INT's +
>>> `_+_`@EXP        = KLabel _+_ corresponding to EXP's +
>>> `X+1`@INT       = term X+1 parsed with INT
>>> `_+_`@INT(X,1)    = same like the above, but in KAST notation with the KLabel fully desugared
>>> `_+_(X,1)`@INT    = same like the above, but in KAST notation to be parsed within the INT module
>>> `X+1`:Int             = runtime cast to sort Int, possibly ambiguous if Int defined in multiple modules
>>> `X+1`:Int@INT    = same like the above, but with Int non-ambiguous (assuming @ binds tighter than :)
>>> `` `X+1`:Int ``@INT    = parsing `X+1`:Int  in module INT
>>> `_+_`@INT(X:Int@INT,1@INT)    = same like the X+1 above, but in fully desugared KAST notation (as I believe it will be stored in the .kore file)
>>>
>>> Some of the grouping backticks above are probably unnecessary, but I put them all to
>>> avoid making that an issue here, because that is really not the issue.  The issue is to choose
>>> some good notation for localname@namespace.  Please propose suggestions (and also try to
>>> argue for them).

>>> On Jul 8, 2015, at 1:10 PM, Dwight Guth <dwight.guth@runtimeverification.com> wrote:
>>>
>>> Now that you suggest it, value@namespace isn't actually that bad a choice. It's a character that isn't that commonly used in programming language syntaxes, is reasonably intuitive (people will recognize it as namespacing analogous to email addresses), and collides with no non-user K syntax. We can even go one step further and tell people to disambiguate between a programming language @ and the K @ using whitespace: ie, similarly to how there must be no whitespace between : and Int in X:Int, we can declare @INT as a single terminal, thus requiring that there be no space between @ and INT in X:Int@INT, which would allow for easy disambiguation in line with existing annotations.

>> ________________________________________
>> From: Radoi, Cosmin A
>> Sent: Saturday, July 11, 2015 10:44 PM
>> To: Dwight Guth; Rosu, Grigore
>> Cc: k-list@cs.illinois.edu
>> Subject: Re: [k-list] design issue: name spaces
>>
>> My personal preference would be “.” if we can parse it unambiguously (Radu?). “:” can be tricky because it may introduce an ambiguity for a human reading the code: `_+_`:INT and `_+_`:Int. It we stick with the capitalized module convention (I’m not a particularly big fan, but it is here already) then at least this is not an issue.
>>
>> The choice of character will also influence the localname-namespace order. To follow current conventions, if we go with “.”,  “namespace.localname” is better. If we go with “:” (or “@“), “localname:namespace” is probably better.
>>
>> Also, if we allow parsing each .k file using a different syntax of the K language (we could do this easily by some annotation at the beginning of the file (e.g., //parser=myFunckyVersionOfTheKSyntax.k), then users can easily choose a different syntax if they dislike the standard.

> From: Radoi, Cosmin A
> Sent: Sunday, July 12, 2015 12:40 PM
> To: Rosu, Grigore
> Cc: Dwight Guth; k-list@cs.illinois.edu
> Subject: Re: [k-list] design issue: name spaces
>
> No, it would be:
>
> `_+_`:INT
> `X+1`:INT
> `_+_`:INT(X:INT.Int, INT.1)
>
> We have three entities: the object (or term, or klabel), the type (or sort, or local name), and the namespace. From your question, I gather that you consider terms as local names.
>
> So there is only the question of how to specify the namespace. I think most languages make a sharp distinction between the object and the type, with the namespace only clarifying the type. Taking this approach, and retaining :/::/… for typing, your examples would become:
>
> 1:INT         = token 1 of INT — Cosmin: which would mean: “1” has some type in module INT, parse it and infer the type. It is basically the same as saying 1:INT.<infer here>
> `_+_`:INT       = KLabel _+_ corresponding to INT’s +
> `_+_`:EXP        = KLabel _+_ corresponding to EXP’s +
> `X+1`:INT       = term X+1 parsed with INT
> `_+_`:INT(X,1)    = same like the above, but in KAST notation with the KLabel fully desugared
> `_+_(X,1)`:INT    = same like the above, but in KAST notation to be parsed within the INT module
> `X+1`:Int             = runtime cast to sort Int, possibly ambiguous if Int defined in multiple modules
> `X+1`:INT.Int    = same like the above, but with Int non-ambiguous (assuming @ binds tighter than :)
> `` `X+1`:Int ``:INT    = parsing `X+1`:Int  in module INT — Cosmin: this is now equivalent to the above
> `_+_`:INT(X:INT.Int,1:INT.Int)    = same like the X+1 above, but in fully desugared KAST notation (as I believe it will be stored in the .kore file)
>
> This approach blurs the distinction between typing with a sort in a module and parsing with a module. Do you still want that distinction? We had a long discussion about this at RV but I don’t remember the conclusion — or whether we simply gave up. I think Grigore, Brandon, and Radu were there.
>
> Cosmin

> On Jul 12, 2015, at 12:36 PM, Rosu, Grigore <grosu@illinois.edu> wrote:
>
>> No, it would be:
>>
>> `_+_`:INT
>> `X+1`:INT
>> `_+_`:INT(X:INT.Int, INT.1)
>
> I find this notation quite confusing.  Mistype the module name INT with Int and you get something else.  Also, Term:Sort means "check at runtime that Term has Sort", while Term:Module means "parse Term with Module", in spite of having the same notation.
>
>> We had a long discussion about this at RV but I don’t remember the conclusion — or whether we simply gave up.
>
> We agreed on the very important issue of having name spaces.  The particular syntax is
> less important and we have not nailed it down then, which is why I sent my message.
>
>> I think most languages make a sharp distinction between the object and the type, with the namespace only clarifying the type.
>
> Well, I think K has stronger requirements than most languages, in that it is meant to support whatever other languages support, plus more.  So it is OK to come up with something more general and stronger, even if that means that we will end up with a novel syntax for it.
>
> Compared to other languages making distinction between objects and types, in K both the objects (terms) and the types (sorts) live in the same universe of "strings that need to be parsed" (some of them in two stages).  With that general picture in mind, I think we only need one construct, simply saying in what module the particular string needs to be parsed.  With the notation I proposed, String@Module.  The same applies for everything, which makes it easy to remember: to sorts, to labels, to terms, etc.  Also, in terms of implementation it should be trivial: String@Module is nothing but #parse(String,Module).
>
> I do not have a strong opinion about any particular notation right now; "@" was an adhoc choice for the sake of having something.  What I'd like to insist though, and quite strongly, is to come up with something uniform and general, and not try to tweak some notation that exists in some other languages and this way ending up with an unintuitive meaning in some cases, or unnecessarily many cases that we or our users need to remember.
>
> Grigore


On Sun, Jul 12, 2015 at 4:25 PM, Radoi, Cosmin A <cos@illinois.edu> wrote:

Yes, using such a notation basically blurs the distinction between typing and specifying the parsing module. The question is whether  this distinction should exist, and, even if it should, is it important enough that the average K user makes it. What I don’t remember from our discussion is whether we agreed to continue having the ability to parse something with a particular module in isolation. I remember Brandon having some objections. Basically, the question was whether term@moduleM should mean that the term is parsed with only the syntax of moduleM (i.e., in isolation from the current, including, module), or with the entire syntax but making sure its sort is from moduleM. I remember we leaned towards the latter, but I’m not sure (I think the main argument for this was that the term may have subterms which have not been yet defined in moduleM). If we did, then I’m not sure we can really retain the concept of “parsing” in a particular module, thus being left with only sorting/typing.

I agree we shouldn’t butcher K for the safe of conformity. I’m just worried that rewriting in general and K in particular seem to be a hard pill to swallow. It has some impact in the research community — but many/most people still do ugly direct AST manipulation — and it has almost no impact on industry at large. I may be wrong, but I think its potential is much/much greater. The problem is that any extra perceived eccentricity reduces its chances of becoming popular.

Cosmin


------------------

> Largest sort of what?

The set of sorts different from K's that a given term can have forms a partial order set, where the partial order is given by the subsort relation; pick the parsing that gives you the largest element of  that poset.

> In this case I conclude we have an overloaded operation and I eliminate the smaller of the two.

How you implement the principle above is your choice.  If you want our feedback on the implementation, let us know.  Otherwise I'm assuming that you are implementing it correctly.

So, are we in agreement that there is no ambiguity left in 

    rule I1 + I2 => (I1 + I2)::Int

?

As a side note, the above rule work as shown because INT comes with parentheses as bracket.  If it didn't have those then one could write (what I's actually prefer to write myself):

    rule I1 + I2 => `I1 + I2`::Int

Grigore
 
 
From: Radu Mereuta [headness13@gmail.com]
Sent: Tuesday, July 14, 2015 10:11 AM
To: Rosu, Grigore
Cc: Moore, Brandon Michael; Radoi, Cosmin A; k-list@cs.illinois.edu
Subject: Re: [k-list] design issue: name spaces

Largest sort of what?

The ambiguity from the left hand side would be something like this:
amb(_+_:Exp*Exp->Exp(I1, I2)
       _+_:Int*Int->Int(I1, I2))

I have 3 sorts in the productions.

So what I currently do, is define a POSet relation between productions based on these factors:
- the two productions have the same klabel
- all NT and terminals are on the same position
- sorts from one production can be <= to sorts from the second production.

In this case I conclude we have an overloaded operation and I eliminate the smaller of the two.


On Tue, Jul 14, 2015 at 9:59 AM, Rosu, Grigore <grosu@illinois.edu> wrote:
Radu,

You are right, my example did not really need a module-space to disambiguate, sort disambiguation suffices.  But the module-space would still be useful when you add things to sort Int outside of the module INT and you do not want to use those for parsing.  Then I re-enforce my previous claim that most users are not going to see the notation we will come up with for name/module-spacing.

Regarding you other, orthogonal point:

> I'm not sure exactly how it should be handled, because the overloaded operators disambiguation
> step won't handle this case since we have different labels on the productions. One ugly thing
> we could do to disambiguate it properly would be:
>
> rule I1:>Exp + I2:>Exp => (I1 + I2):INT

Please no, this look horrible!  I thought that we agreed, long ago, to always choose the largest non-KItem sort for any term which is not explicitly cast.  So in rule 

   rule I1 + I2 => (I1 + I2)::Int

The first I1+I2 should parse to Exp > Int, so _+_:Exp*Exp->Exp will be chosen, while for the explicitly cast (I1 + I2)::Int we's choose _+_:Int*Int->Int.

Grigore
 
 
From: Radu Mereuta [headness13@gmail.com]
Sent: Tuesday, July 14, 2015 9:21 AM
To: Rosu, Grigore
Cc: Moore, Brandon Michael; Radoi, Cosmin A; k-list@cs.illinois.edu

Subject: Re: [k-list] design issue: name spaces

Let me try and understand what should happen when you write: 

 rule I1 + I2 => (I1 + I2)@INT

I assume you will write this in a module called TEST

module TEST
imports BUILTIN-INT
 syntax Exp ::= Exp "+" Exp | Int
 rule I1 + I2 => (I1 + I2)@INT
endmodule

Right now we include BUILTIN-INT in order to parse _+Int_
So you could be able to disambiguate the right hand side just by annotating the term with the correct sort:
 rule I1 + I2 => (I1 + I2):INT

The left will still be ambiguous. I'm not sure exactly how it should be handled, because the overloaded operators disambiguation step won't handle this case since we have different labels on the productions. One ugly thing we could do to disambiguate it properly would be:

 rule I1:>Exp + I2:>Exp => (I1 + I2):INT

This would force the left hand side variables to be seen as Exp by the _+_:Exp, and invalidate any parse with _+_:Int




On Tue, Jul 14, 2015 at 9:09 AM, Rosu, Grigore <grosu@illinois.edu> wrote:
I agree with Brandon's suggestion.  Nevertheless, it is useful for all of us to be in synch with the general notation upfront, because whatever that ends up being is what I think we should also use for terms and sorts.

Grigore
 
 
From: k-list-bounces@cs.uiuc.edu [k-list-bounces@cs.uiuc.edu] on behalf of Moore, Brandon Michael [bmmoore@illinois.edu]
Sent: Tuesday, July 14, 2015 8:52 AM
To: Radu Mereuta; Radoi, Cosmin A
Cc: k-list@cs.illinois.edu
Subject: Re: [k-list] design issue: name spaces

I think annotating a subterm with a module can be implemented on top of
the existing parser as a disambiguation filter, but if you are worried about
the complexity it might be best to first implement the part of the proposals
that allow disambiguating label and sort names.

Brandon

From: k-list-bounces@cs.uiuc.edu [k-list-bounces@cs.uiuc.edu] on behalf of Radu Mereuta [headness13@gmail.com]
Sent: Monday, July 13, 2015 4:12 PM
To: Radoi, Cosmin A
Cc: k-list@cs.illinois.ed
Subject: Re: [k-list] design issue: name spaces

To clarify a few things. When you say `parse(InputString, ParsingModule, StartSort)` you whant he syntax from the ParsingModule, and everything that is included in that one. The current module where you are calling from, has nothing to do with parsing. If I want to parse a program, I want to specify exactly what I want for my language, and nothing else.

Regarding the syntax, from a parsing perspective, I don't have a preference at the moment. We just have to try a few different approaches and see how it looks in the code. It's kind of hard to anticipate what kind of problems we may find until we have a working prototype and test a few examples.