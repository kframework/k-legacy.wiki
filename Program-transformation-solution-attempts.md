### Example language

`syntax Exp ::= "x" | "y" | "z" | Exp "*" Exp`

`rule [s] x => z`

### `all`

Applies `s` to all `t`'s subterms, and succeeds if all subterms succeed. 

```
s(x * x) => z * z
s(x * y) => x * y
```

It could be seen as a generalization of k's `strict`. It applies `s` to all children and succeeds if `s` succeeds for all of them. `strict` could be seen as doing the same thing, where "succeeds" means `isResult`.

This brings forward a more interesting discussion:

Could we make a parallel between "stuck" and "failed". Could we see a computation that is stuck with something atop the k cell as a computation that failed. Inversely, could we encode strategy failure as "stuck" with something atop the "monitor" (or different cell)?

##Deprecated discussion

Something along the lines of the following (partial) implementation for `all`:

```
rule <k> T(C1 R) => C1 ~> T(HOLE(C1) R) </k> <m> all(S) => S ~> all(S) ...</m>
rule STUCK <k> _ ~> T(HOLE(C1) R) => T(C1 R) </k> <m> S ~> all(S) => false ...</m>
rule <k> T(R) </k> <m> S ~> all(S) => true</m> if isResult(R)
```

Assuming `T` is AC.

A problem with this approach is that if `S` has side effects, they will not be rolled back on failure. Whether this is a good thing or not is an open discussion.

# Solution attempt 1

Now, slowly through the operators:

Assuming that when no rule can be applied, the engine adds a cell `<blocked/>`. We also have the rule: 

```
rule <blocked/> <m> X => false ...</m>
```

### `<*`

```
rule <m> A <* B => A ~> HOLE <* B ...</m> <k> X => X ~> SNAPSHOT(X) ... </k>
rule <m> true <* B => B ...</m>
rule <m> false <* B => false ...</m>
rule <m> true ~> HOLE <* B => true <* B ...</m> <k> X ~> SNAPSHOT(_) => X ...</k>
rule <m> false ~> HOLE <* B => true <* B ...</m> <k> _ ~> SNAPSHOT(X) => X ...</k>
```

### `<+`

```
rule <m> A <+ B => A ~> HOLE <+ B ...</m>
rule <m> false <+ B => B ...</m>
rule <m> true <+ B => true ...</m>
rule <m> true ~> HOLE <+ B => true <* B ...</m> <k> X ~> SNAPSHOT(_) => X ...</k>
rule <m> false ~> HOLE <+ B => true <* B ...</m> <k> _ ~> SNAPSHOT(X) => X ...</k>
```

### `child`

```
rule <m> child(A) => A ~> child(HOLE) ...</m> <k> O(X) => X ~> O(HOLE(X)) ...</k>
rule <m> true ~> child(HOLE) => true ...</m> <k> X ~> O(HOLE(_)) => O(XRes) ...</k>
rule <m> false ~> child(HOLE) => false ...</m> <k> _ ~> O(HOLE(X)) => O(X) ...</k>
```

# Solution attempt 2

### `<blocked/>`

When the computation cannot proceed anymore, a `<blocked/>` marker cell is added.

To integrate this with rules, we have a rule that marks the blocked cell:

`rule <blocked/> <m> E => false ...</m>`

### Builtin cooling rules
```
rule <m> true ~> S => S[true/HOLE] ...</m> <k> X ~> E => E[X/HOLE(_)] </k>
rule <m> false ~> S => S[false/HOLE] ...</m> <k> _ ~> E => E[X/HOLE(X)] </k>
```

### `if`

```
 rule <m> if C then A else B => C ~> if HOLE then A else B ...</m> <k> X => X ~> HOLE(X) ...</k>
 rule <m> if true then A else B => A ...</m> 
 rule <m> if false then A else B => B ...</m> <k> _ ~> HOLE(X) => X ~> HOLE(X) ...</k>
```

### `<+`

`rule <m> A <+ B => if A then true else B ... </m> `

### `<*`

`rule <m> A <* B => if A then B else false ... </m> `

### `+`

`rule <m> A + B => A <+ B ...</m>`

### `strict`

`rule <m> strict(1, A) => A ...</m> <k> E(Y ...) => Y ~> E(HOLE(Y), ...)`
  
### `repeat`

`rule <m> repeat(A) => if A then repeat(A) else true </m>`

### `bottomup`

`rule <m> bottomup(A) => A ~> bottomup(A)  ... </m> <k> E(S:KList A) => A ~> E(S:KList) ... </k>`
to which we have to add a way of tracking that we've heated each subterm of E

# To figure out

 - can I (currently) match on a variable which is a KLabel?
 - can I iterate of the elements of a KList ? 