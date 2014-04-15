### New terminology

1. Outer

    The first stage of the parser is now simple called **outer**.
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

### Modifiers

KAST is the new KORE. We are doing away with "KORE" and "KIL" (and probably others) in favor of using KAST (or K) with a qualifier. The following table shows an *incomplete* set of possible combinations:

("outer" | "inner" | "program") ("KAST" | "K" | \epsilon) ("parser", "file", "data structures", "grammar")

### Whiteboard concepts

Going over the list of things that need to be named ([center green on the whiteboard](https://www.icloud.com/photostream/#A25qXGF1hfVvu;C22373F3-4E4F-4D5C-A34B-151FCA14DACE)), we now have these names (in **bold**):

1. GeneriK | Basic | Outer | AbstraKt => **outer**
<br/>The first stage of the parser is now simply called **outer**.
<br/>*Cosmin: I put "outer KAST" in the combinations above but it seems that it doesn't really make sense. The outer parser is independent of whether the syntax is KAST or concrete, right? Radu: Yes.*

2. KAST (without prime) => **program KAST**
<br/> 2.1. KAST' (prime), which includes "=>", variables, etc., => **inner KAST**. Usually, when saying just KAST, one assumes the more comprehensive version which includes rewrites, variables, cells, etc. If you want to restrict it, you'll have to add a qualifier, e.g., program KAST, rewrite-less KAST. 

3. KORE  | (GeneriK + KAST) => **KAST**
<br/> KIL => **KAST data structures**

4. Concrete (without prime) = user defined => **concrete program** | **program**
<br/> (simply a program)
<br/> Concrete' = Concrete + K => **inner K** | **concrete inner K** (if you want to be very precise)
<br/> (a program with rewrite rules, etc, but without outer)
<br/> *Cosmin: I went out on a limb here and got rid of "concrete" as necessary. As I understand, Concrete' is essentially the inner .K representation. I think in most cases it is clear from the context whether we're referring to concrete or not. When it is not, qualifying with KAST or concrete will solve the problem.*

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