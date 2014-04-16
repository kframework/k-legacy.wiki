### New terminology

1. Outer

    The first stage of the parser is now simply called **outer**.
This includes the fixed grammar of modules, syntax definitions, etc,
leaving out only the bodies of rule/context/configuration declaratiions,
which are called "bubbles".

1. Inner

    Inner refers generically to the parser that parses the contents of the
bubbles, e.g. when discussing how the outer parser determines where a bubble
ends, and exactly what text is passed through to the inner parser.
There are currently two choices for the inner parser:

1. KAST

    KAST is the new name for "KORE" and "KIL" (and probably others).
KAST describes the fully labeled way of writing terms and rewrites which
is independent of the object language of the definition.
See the [[KAST Page|GeneriK,-KAST-and-KORE]] for more details.

    Unqualified, KAST refers to the full version including variables,
rewrites, cells, etc.
Variants like rewrite-free terms for reading/printing configurations
will be named with affixes, like "program KAST".

    The KAST language is designed to be easily parseable with a variety
of tools, to be usable for interfacing with other tools and programs.

    KAST mostly means just the inner language, but we might say KAST
for the outer syntax plus KAST taken together - especially when talking
about a single parser implementation that does both parsing jobs at once.

1. K or Concrete

    The language including user syntax along with K stuff can be called simply K, or
Concrete if saying just K would be too ambiguous with talking about the K tool
or framework in general. We'll see how often we need one or the other.

    This uses the version of user syntax which includes every production visible from
the main semantics module, using the full autoincludes module. Attributes
controlling exactly what to include are interpreted in "rule" mode.

    Two other languages include the user syntax. Neither are useful as an
inner parser

1. Ground

    The ground language is just like the K language, except it doesn't
include variables or rewrites from the K stuff, and interprets attributes
in "ground" mode.

    This is available for providing a complete starting configuration
for execution, because many language have identifiers which conflict
with K variables. Tagging the Id token to be left out of the concrete
parser avoids ambiguities there, including it in the ground parser and
leaving out K variables makes writing starting configurations much more
convenient.

    Perhaps this language could be eliminated with another solution to
the variable-vs-id problem.

1. Program

    The final language including user syntax is called Program,
this language includes just the user syntax without any K
stuff, for parsing files of exactly the desired object language.

     The syntax is gathered starting from the main syntax module,
uses the syntax version of the autoincludes module,
and interpretes attributes in "program" mode.
Also, List productions in the Program grammar
use the empty production rather than `.ListName`
for writing the empty list.

* K stuff

    "K stuff" is a technical term for variables, rewrites, cells, and the K bracket, taken together.
These are the things included in a language to make it possible to write rules.

### Modifiers

Several of the languages above may be used for a few purposes with slightly different restrictions.
For example, a `--search` pattern is in the Concrete syntax, except it may not contain rewrites.
Also, need to distinguish the specification from the implementation from text written
in any of these language.

Rather than inventing unrelated terms for each of these cases we'll use extra words.

* syntax/grammar/language refer to the languages themselves
* implementation/parser refer to an implementation or generated parser.
Say "Concrete parser" rather than "K parser" for the Concrete parser,
because K parser sounds too might like the new parser framework
* "inner" and "outer" can modify the names of the inner languages,
as "Outer Concrete" or "Inner KAST". "Inner" makes explicit the
default interpretation that we are talking strictly about the
inner language. "Outer" means to think of a combined language
of the outer language and an inner language, especially in the
context of discussing a single parser that parses both as
a single operation.

    Brandon: I think "Outer KAST" sounds a bit funny for the combined grammar.
We already have "K file" and "KAST file", so I think we'll need the "Outer"
only if we're actually talking about a single-phase parser that gets bubbles
along with outer syntax, and for that I like "combined" better as a prefix.

* "KAST file" means a K definition where all rules are written in KAST,
and maybe with addition restrictions for fast and easy parsing when
we use .kast files to cache the compiled version of library files.
* "K file" means the usual K definition file, allowing the Concrete
syntax to be used in rules. We'll have an attribute to request
that particular rules be parsed with the KAST parser, so
"K file" is preferred over "Concrete file".

* variable-free / rewrite-free / etc. may be used to refer to subsets
of the languages forbidding those features. ground is a synonym for
variable-free and both almost certainly imply rewrite-free
(unless in the context of some discussion where variable-free
rewrite rules make sense).

    Used as a prefix, program means leaving out all the K stuff -
no variables, no sort annotations, no rewrites, no cells.
Probably only "program KAST" makes sense, the Program language
already doesn't include that stuff, and the other grammars
incorporating user syntax exist specifically to allow some
K stuff.

* KAST implementation/classes/data structures refer to the Java
classes the K implemenation actually uses.
Other grammars are parsed into the same classes
(perhaps passing through a different representation
during paring). We used to call this KIL.
Note these also include the classes for representing
the outer syntax.

### Whiteboard concepts

Going over the list of things that need to be named ([center green on the whiteboard](https://www.icloud.com/photostream/#A25qXGF1hfVvu;C22373F3-4E4F-4D5C-A34B-151FCA14DACE)), we now have these names (in **bold**):

1. GeneriK | Basic | Outer | AbstraKt => **outer**
<br/>The first stage of the parser is now simply called **outer**.
<br/>*Cosmin: I put "outer KAST" in the combinations above but it seems that it doesn't really make sense. The outer parser is independent of whether the syntax is KAST or concrete, right? Radu: Yes.*

2. KAST (without prime) => **program KAST**
<br/> 2.1. KAST' (prime), which includes "=>", variables, etc., => **inner KAST**. Usually, when saying just KAST, one assumes the more comprehensive version which includes rewrites, variables, cells, etc. If you want to restrict it, you'll have to add a qualifier, e.g., program KAST, rewrite-less KAST. 

3. KORE  | (GeneriK + KAST) => **KAST**
<br/> KIL => **KAST data structures**

4. Concrete (without prime) = user defined => **program**
<br/> (simply a program)
<br/> Concrete' = Concrete + K => **K** | **Concrete**
<br/> (a program with rewrite rules, etc, but without outer)
<br/> *Cosmin: I went out on a limb here and got rid of "concrete" as necessary. As I understand, Concrete' is essentially the inner .K representation. I think in most cases it is clear from the context whether we're referring to concrete or not. When it is not, qualifying with KAST or concrete will solve the problem.*
<br/> *Brandon: It's not really correct to say Concrete' = Concrete+K because we gather user syntax from different modules for the Concrete and Program parsers

5. Full K = GeneriK + Concrete' => **K**

In summary, we got rid of "KORE", "KIL", "GeneriK", and their primed versions.

### Current definitions

We are left with: 

| term | definition |
|------|------------|
| **KAST** | the easy to parse representation |
|**outer** | the language-independent part of K parsed first (without the interspersed "=>", variables, etc.) |
|**inner** | the representation for the actual program bubbles, it only makes sense when used as a qualifier, e.g., "inner KAST", "inner K", "inner KAST parser" |
|**concrete** | (optional) emphasizes that something is not KAST |
|**program** | "inner" without "=>", variables, etc. |
|**stuff** | the K-specific stuff that is mixed with the program ("=>", variables, cells, labels) |

### Correspondence between grammar and parser names

(Radu's figure on the top-right in the linked image above)

| grammar \ parser | outer | program | rules | ground | KAST |
|------------------|-------|---------|-------|--------|------|
| modules          |   X   |         |       |        |      |
| user syntax      |       |  X      |  X    |    X   |      |
| ids              |       |  X      |       |    X   |      |
| variables        |       |         |  X    |        |  X   |
| cells            |       |         |  X    |    X   |  X   |
| rewrites         |       |         |  X    |    X   |  X   |
| labels           |       |         |  X    |    X   |  X   |

### Finalizing the names

Please raise any issues below, or comment in italic, signed with your name, above (e.g., *Cosmin: I'm commenting here*). 