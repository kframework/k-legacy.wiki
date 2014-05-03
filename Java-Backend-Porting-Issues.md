This page lists java backend porting issues.

### MINT module

MINT module does not work at the
[unified-builtins2](https://github.com/kframework/k/tree/297c16763497cea5fc626c1df168536ddd7f2a96)
and
[kore-unified-builtins](https://github.com/kframework/k/tree/2cbe49f10b96d8484daa36713e64bd85fd24d14e)
branches.

### SUBSTITUTION module

SUBSTITUTION module is not fully supported at the
[master](https://github.com/kframework/k/tree/37b12a4d06098bc5331096038106109d720a3b43)
branch, since it contains *deep* rewrites.

For example,
```
Exception in thread "main" java.lang.AssertionError: Deep rewrites are currently not allowed in function rules.
       at org.kframework.compile.transformers.AddInjections.transform(AddInjections.java:135)
       at org.kframework.compile.transformers.AddInjections.transform(AddInjections.java:30)
       at org.kframework.kil.Rule.accept(Rule.java:78)
       at org.kframework.kil.visitors.CopyOnWriteTransformer.transform(CopyOnWriteTransformer.java:79)
       at org.kframework.kil.Module.accept(Module.java:102)
       at org.kframework.kil.visitors.CopyOnWriteTransformer.transform(CopyOnWriteTransformer.java:46)
       at org.kframework.compile.transformers.AddInjections.transform(AddInjections.java:48)
       at org.kframework.compile.transformers.AddInjections.transform(AddInjections.java:30)
       at org.kframework.kil.Definition.accept(Definition.java:110)
       at org.kframework.compile.utils.CompilerTransformerStep.compile(CompilerTransformerStep.java:24)
       at org.kframework.compile.utils.CompilerSteps.compile(CompilerSteps.java:42)
       at org.kframework.kompile.KompileFrontEnd.genericCompile(KompileFrontEnd.java:180)
       at org.kframework.kompile.KompileFrontEnd.kompile(KompileFrontEnd.java:146)
       at org.kframework.kompile.KompileFrontEnd.main(KompileFrontEnd.java:72)
       at org.kframework.main.Main.main(Main.java:48)
```

### Rule ```isSort```

Custom rules of determining sorts at runtime ```isSort``` does not work.

```
Exception in thread "main" java.lang.AssertionError: unexpected sort predicate rule: rule isVal('@Ref(_,_,_)(B:K,, N:K,, S:K)) => '_andBool_('_andBool_('_==K_(isBase(B:K),, Bool(#"true")),, '_==K_(isVar(N:K),, Bool(#"true"))),, '_==K_(isBool(S:K),, Bool(#"true"))) requires [] ensures []
        at org.kframework.backend.java.kil.Rule.<init>(Rule.java:97)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:665)
        at org.kframework.kil.Rule.accept(Rule.java:78)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:701)
        at org.kframework.kil.Definition.accept(Definition.java:110)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transformDefinition(KILtoBackendJavaKILTransformer.java:103)
        at org.kframework.backend.java.symbolic.JavaSymbolicBackend.lastStep(JavaSymbolicBackend.java:66)
        at org.kframework.main.LastStep.compile(LastStep.java:21)
        at org.kframework.main.LastStep.compile(LastStep.java:10)
        at org.kframework.compile.utils.CompilerSteps.compile(CompilerSteps.java:42)
        at org.kframework.kompile.KompileFrontEnd.genericCompile(KompileFrontEnd.java:180)
        at org.kframework.kompile.KompileFrontEnd.kompile(KompileFrontEnd.java:146)
        at org.kframework.kompile.KompileFrontEnd.main(KompileFrontEnd.java:72)
        at org.kframework.main.Main.main(Main.java:48)
```

```
Exception in thread "main" java.lang.AssertionError: unexpected sort predicate rule: rule isBase(GeneratedFreshVar24:Primitive) => Bool(#"true") requires [] ensures []
        at org.kframework.backend.java.kil.Rule.<init>(Rule.java:99)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:665)
        at org.kframework.kil.Rule.accept(Rule.java:78)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:701)
        at org.kframework.kil.Definition.accept(Definition.java:110)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transformDefinition(KILtoBackendJavaKILTransformer.java:103)
        at org.kframework.backend.java.symbolic.JavaSymbolicBackend.lastStep(JavaSymbolicBackend.java:66)
        at org.kframework.main.LastStep.compile(LastStep.java:21)
        at org.kframework.main.LastStep.compile(LastStep.java:10)
        at org.kframework.compile.utils.CompilerSteps.compile(CompilerSteps.java:42)
        at org.kframework.kompile.KompileFrontEnd.genericCompile(KompileFrontEnd.java:180)
        at org.kframework.kompile.KompileFrontEnd.kompile(KompileFrontEnd.java:146)
        at org.kframework.kompile.KompileFrontEnd.main(KompileFrontEnd.java:72)
        at org.kframework.main.Main.main(Main.java:48)
```

### List, Map, Set, Bag

These builtin data structures work differently between the
[master](https://github.com/kframework/k/tree/37b12a4d06098bc5331096038106109d720a3b43)
and
[unified-builtins2](https://github.com/kframework/k/tree/297c16763497cea5fc626c1df168536ddd7f2a96)
branches.
A documentation is needed.

Change rules

 * List
  * List => MyList
  * .List => .MyList
  * ListItem(_) => MyListItem(_)
  * syntax ListItem => syntax KItem
    and use the wrapper MyListItem(_)

 * Set
  * Set => MySet
  * .Set => .MySet
  * SetItem(_) => MySetItem(_)

 * Map
  * Map => MyMap
  * .Map => .MyMap
  * _ |-> _ _ |-> _ => _ |-> _, _ |-> _




### Labels shared in multiple productions

It does not work when a label is shared in multiple productions where the productions have different arguments sorts and only part of them are function.

This problem appears especially when you use builtin operators (labels) such as ```_in_```, ```_[_]```.

For example,
```
Cannot determine if the KLabel '_in_ is a function symbol because there are multiple productions associated with this KLabel: 
[Expression "in" Expression , K "in" MyBag , K "in" MyList , K "in" MySet ]
```
```
Cannot determine if the KLabel '_[_] is a function symbol because there are multiple productions associated with this KLabel: 
[Map "[" Map "]" , MemberExpression "[" Expressions "]" , CallExpression "[" Expressions "]" ]
```

### ```context``` and ```strict```

If it does not work with rules along with ```context``` or ```strict```, then change ```K``` to ```KItem```. In the Java backend, ```K``` only means that a list of ```KItem```s separated by ```~>```.

```
Exception in thread "main" java.lang.ClassCastException: org.kframework.backend.java.kil.KItemProjection cannot be cast to org.kframework.backend.java.kil.KItem
        at org.kframework.backend.java.indexing.IndexingPair.getIndex(IndexingPair.java:25)
        at org.kframework.backend.java.indexing.IndexingPair.getIndexingPair(IndexingPair.java:58)
        at org.kframework.backend.java.kil.Term$1.visit(Term.java:57)
        at org.kframework.backend.java.kil.Cell.accept(Cell.java:115)
        at org.kframework.backend.java.symbolic.BottomUpVisitor.visit(BottomUpVisitor.java:67)
        at org.kframework.backend.java.kil.CellCollection.accept(CellCollection.java:164)
        at org.kframework.backend.java.symbolic.BottomUpVisitor.visit(BottomUpVisitor.java:60)
        at org.kframework.backend.java.kil.Term$1.visit(Term.java:59)
        at org.kframework.backend.java.kil.Cell.accept(Cell.java:115)
        at org.kframework.backend.java.symbolic.BottomUpVisitor.visit(BottomUpVisitor.java:67)
        at org.kframework.backend.java.kil.CellCollection.accept(CellCollection.java:164)
        at org.kframework.backend.java.symbolic.BottomUpVisitor.visit(BottomUpVisitor.java:60)
        at org.kframework.backend.java.kil.Term$1.visit(Term.java:59)
        at org.kframework.backend.java.kil.Cell.accept(Cell.java:115)
        at org.kframework.backend.java.kil.Term.getIndexingPairs(Term.java:53)
        at org.kframework.backend.java.kil.Rule.<init>(Rule.java:64)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:665)
        at org.kframework.kil.Rule.accept(Rule.java:78)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transform(KILtoBackendJavaKILTransformer.java:701)
        at org.kframework.kil.Definition.accept(Definition.java:110)
        at org.kframework.backend.java.symbolic.KILtoBackendJavaKILTransformer.transformDefinition(KILtoBackendJavaKILTransformer.java:103)
        at org.kframework.backend.java.symbolic.JavaSymbolicBackend.lastStep(JavaSymbolicBackend.java:66)
        at org.kframework.main.LastStep.compile(LastStep.java:21)
        at org.kframework.main.LastStep.compile(LastStep.java:10)
        at org.kframework.compile.utils.CompilerSteps.compile(CompilerSteps.java:42)
        at org.kframework.kompile.KompileFrontEnd.genericCompile(KompileFrontEnd.java:180)
        at org.kframework.kompile.KompileFrontEnd.kompile(KompileFrontEnd.java:146)
        at org.kframework.kompile.KompileFrontEnd.main(KompileFrontEnd.java:72)
        at org.kframework.main.Main.main(Main.java:48)
```

====

### New casting operators

Although it is not directly related to the java backend, the recent version of K has introduced a new casting operators and broken the backward compatibility.

Refer to the source code comments:
https://github.com/kframework/k/blob/37b12a4d06098bc5331096038106109d720a3b43/src/javasources/KTool/src/org/kframework/kil/Cast.java#L19