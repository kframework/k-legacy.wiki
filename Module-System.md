This page will eventually explain the K module system.
The theoretical foundations are based on categorical pushouts and colimits, and are explained to some extent in these two papers:

* [Abstract Semantics for K Module Composition](http://dx.doi.org/10.1016/j.entcs.2014.05.007)
* [Composing Hidden Information Modules over Inclusive Institutions](http://dx.doi.org/10.1007/978-3-540-39993-3_7)

K does not provide parametric modules, or support for hiding, or renaming yet, but it will eventually.

### Pushouts

The main categorical operation operation that models K's intended module semantics below is that of a [pushout](https://en.wikipedia.org/wiki/Pushout_(category_theory)).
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

### KORE versus Frontend

All symbols will be fully qualified in KORE with the module in which they were introduced.
Here is another example, to consolidate the concept.
If module `M1` introduces symbol (sort or KLabel) `Sym` for the first time, and then modules `M2` and `M3` both import `M1` and add more stuff to `Sym`, and then module `M4` imports `M2` and `M3` and does more with `Sym`, then in all these 4 modules, in KORE, `Sym` will actually be `Sym@M1`.
On the other hand, if there is no `M1` but only `M2` and `M3` each introducing their own symbol `Sym` and `M4` imports both `M2` and `M3`, then `M2` will refer to its `Sym` as `Sym@M2`, `M3` will refer to its `Sym` as `Sym@M3`, and `M4` will refer to the two *distinct* `Sym` symbols as `Sym@M2` and `Sym@M3`, respectively.

The above is, again, valid for KORE definitions.
So in KORE definitions the symbol name will already tell you where the symbol was declared!
So one less complex API method needed.



In the frontend we will, of course, do some module inference, so that people will not have to tag symbols with their defining modules most of the time, but there are situations where inference cannot disambiguate.
For example, in the fourth case above, if one just writes `s` in `P` then an ambiguous parsing/inference error will be reported.
But any of `z`, `x`, or `y` can be inferred their modules in `P`. 

# 

# Qualified Sorts

All sorts will be fully qualified in KORE with the module in which they were introduced. For example, if module M1 introduces sort Exp for the first time, and then modules M2 and M3 both import M1 and add more stuff to Exp, and then module M4 imports M2 and M3 and does more with Exp, then in all these 4 modules, in KORE, the Exp sort will actually be M1.Exp.  On the other hand, if there is no M1 but only M2 and M3 each introducing their own sort Exp and M4 imports both M2 and M3, then M2 will refer to its Exp as M2.Exp, M3 will refer to its Exp sort as M3.Exp, and M4 will refer to the two *distinct* Exp sorts as M2.Exp and M3.Exp.

The above is, again, valid for KORE definitions.  So in KORE definitions the sort name will already tell you where the sort was declared!  So one less complex API method needed.  Of course, at the level of Full K, in the frontend, things will be a bit more complicated, because we want users to just write Exp.  The front end will attempt to infer a unique module name M so that M.Exp makes sense, and if not possible, it will issue an error.  Of course, users will also be given the option to tag sorts with module names in order to disambiguate.  For example, if they write M.Exp then the frontend will start searching for Exp starting with module M, and if module M0 is found unambiguously to have defined sort Exp, then M.Exp will be replaced with M0.Exp in the generated KORE.

The main reason for the feature above is to allow us to define language translators in K.  For example, I may want to define a translator from C to Java.  In that case, I have to define a module that imports both C and Java.  Now if C and Java happen to each have a sort named Exp, then we are in trouble.  We do not want to have to modify any of the existing semantics in order to define a translator from one to the other.  With the above, we can now write something like this:

    syntax Java.Exp ::= "translate" C.Exp

The only tricky issue here is whether we can re-declare a sort Exp in a module M2 that imports a module M1 which already declares sort Exp.  I think we should simply disallow that, because otherwise things can get too complicated; I don't think we really need this generality.  Also, one is supposed to know what one imports, so one should not override an imported sort name "by mistake".