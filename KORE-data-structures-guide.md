Please read the [KAST and KORE guide](https://github.com/kframework/k/wiki/KAST-and-KORE) first. This page assumes you're already familiar with the details of KAST and KORE, and only provides information on their usage as data structures.

The data structures are a programatic representation of [KORE's syntax](https://github.com/kframework/k/blob/master/kernel/src/test/resources/kast/kore.k) (the syntax may be a bit outdated until Radu merges from kast-in-k). Each production in the syntax has a corresponding KORE interface or class with a very similar name. There are types (interfaces or classes) corresponding to each sort. For KAST (inner KORE), the types have the same name as the sort, e.g., we have the `KList` type corresponding to the `KList` sort. For outer KORE, the types have the same name as the sorts, with the `K` prefix dropped. For the `KSentence` sort, we have the `Sentence` type. The constructor for the type associated with each production is specified by the `hook` attribute of the production.

*I know several people asked for JavaDoc, and I actually started working on them, but then realized that it is not such a good idea. Having JavaDoc allows me to describe a rather large API, which may contain bugs. Describing the API by hand, on the wiki, forces me to keep it small. Also, if the API is too large to be described in a wiki page, we have failed.*

## KAST (inner KORE)

We describe all KORE KAST types below. When the type is followed by a parameter list it means those parameters can be used to construct the type.

The following types are extensible:

- `K` is the top of the hierarchy. Almost everything in KAST is a `K`.
- `KItem extends K` 
- `KLabel(String name)`
- `KToken(Sort sort, String s) extends KItem`
- `Sort(String name)`
- `KCollection extends K` represents any `K` which has child terms.

The following types are implementations, i.e. final classes:

- `KString(String s)`
- `KList(K... ks) extends KCollection`
- `KApply(Klabel label, KList klist) extends KCollection, KItem`
- `KUninterpretedToken` is a `K` token which has not been downtermed. Do not construct directly but via `KToken(...) ` as mentioned above.
- `ConcreteKLabel extends KLabel` is a `KLabel` with no special signification. Again, do not construct directly but via `KLabel(...) ` as mentioned above.
- `KSequence(K... ks) extends KCollection` 
- `KVariable(String name) extends KItem`
- `KRewrite(K left, K right) extends KCollection`

### `KCollection`

`KCollection` represents a `K` which has child `K`s. It provides for its extending classes the following methods:

- `String mkString(String separator)` concatenates all elements with the gives separator and returns the resulting `String`.
- `List<K> list()` of the children.
- `java.util.stream.Stream[K] stream()` of the children.
- `Int size()`
- `boolean isEmpty()`
- `This map(Function<K, K>)`, where `This` is the type of the extending class (partial implementation because it requires hand-written code for each extending class -- due to limitations in the Java compiler).

Any of the `KCollection` implementations above can also be constructed by passing in an `Iterable<K>` instead of a vararg list of arguments.

### `Attributes`

There is a non-`K` object `Attributes(Set<K> attributes)` which holds the attributes for each `K`. Almost all constructors of `K` types have an overloaded version which also takes an `Attributes` as the last argument. Futhermore, all `K`s have a `This copy(att: Attributes)` method which makes a copy of the `K` with new attributes. `This` is the type of the actual subclass of `K` being copied.

For now, the `Attributes` class is very basic. We'll make it smarter as the need arises. I don't want to make it more complex then necessary by trying to anticipate future uses.

### Extending the KORE classes

The KORE classes were designed with extensibility in mind. The first list of types above can be extended to create new classes which blend seamlessly. Frontends, backends, or compiler passes may add other classes for their own purposes, but those classes will not live in the .kore package. Still, following the interface will allow them to be pretty-printed, visited, etc. using the common infrastructure.