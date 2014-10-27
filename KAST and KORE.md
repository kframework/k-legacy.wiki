__Grigore: This page is for developers and it is under heavy development.  I (Grigore) will send a message to the k-list when done.__

# Overview

KAST, abbreviating *K abstract syntax tree* or *K AST*, is a generic, abstract
syntax notation for the user-defined concrete syntax in K sentences.
When writing sentences using KAST, users have to replace concrete
language syntax, e.g.

    if (B) S1 else S2

with syntax in labelled form, e.g.

    `if(_)_else_`(B,S1,S2)

KAST serves two major purposes:
(1) it serves as an escape mechanism to avoid parsing ambiguities in sentences; and
(2) it can be parsed using the generic K parser in one pass, avoiding the expensive
step of generating parsers for the user-defined syntax combined with the generic K syntax.

KORE is a minimal fragment of K, powerful enough to represent any K definition without
any loss.
KORE essentially does two thinks:
(1) it uses KAST for user-defined syntax; and
(2) it desugars K's derived syntax; e.g., in KORE we write

    syntax Sort ::= Production1
    syntax Sort ::= Production2

instead of

    syntax Sort ::= Production1
                  | Production2

Being minimal, each of KORE's syntactic constructs is absolutely needed.
Moreover, for each KORE syntactic construct there is precisely one K API construct,
and all the K tools, including the K compiler and K runner operate directly on
these data-structures.
This allows, in particular, users to develop K definitions directly in Java using
the K API, which corresponds to writing KORE definitions but skipping their parsing.

#KORE

The syntax of KORE, defined using K, can be found [HERE](https://github.com/kframework/k/blob/kast-in-K/samples/kast/kore.k).
__(Grigore: change this link after we merge)__
KORE defines a core subset of K, with the property that any K definition can be
mechanically translated to a definition using only KORE.
An additional property of KORE is that we do not want to lose anything from
the original definition.
For example, we do not want to lose the capability to pretty-print terms
based on the original syntax, or the capability to report error messages
referring to constructs in the original definition.

We designed KORE based on the following three requirements:

1. KORE is a fragment of K, that is, any KORE definition is also a K definition

2. Any K definition can be easily translated to KORE (linearly, both in time and space)

3. It is minimal with the properties above

-- don't forget: in KORE each production comes with an explicitly given KLabel.

# Examples

Several examples of languages written in KORE can be found [HERE](https://github.com/kframework/k/blob/kast-in-K/samples/kast/).
__(Grigore: change this link after we merge)__

# From K to KORE

## Default KLabels

KORE expects that all productions have explicit KLabels in their list of attributes.
Therefore, from KORE's perspective, the particular KLabel name associated to a production is irrelevant.
That is frontend's problem.
For example, if we decide that we want the various lists over related sorts, e.g., `ExpList`, `IntList`, `ValList`, to all have the same KLabel `_,_`, like we do now, then the frontend will assign all three comma productions the same KLabel, `_,_`.
If we decide that we want them to have different KLabels, for example for a particular backend, then we can instruct the frontend to associate them distinct KLabels, e.g.,

    `_,_:ExpList*ExpList->ExpList`
    `_,_:ValList*ValList->ValList`
    `_,_:IntList*IntList->IntList`

Anyway, the point is that it is not KORE's problem, and that we should start with whatever default we have now in the frontend, but likely allow more flexibility in it later on, to accommodate backends which do not want to calculate the least sort of a term dynamically.

## Lists, Sets, Bags and Matching Modulo

All these collections can be defined with just attributes in KORE (like in Maude).

An associative list:

    syntax SortList ::= Sort
    syntax SortList ::= ".SortList"
    syntax SortList ::= SortList "," SortList  [assoc unit(.SortList)]

Or, alternatively, if one prefers KLabels only, then

    syntax KLabel ::= ".SortList"
    syntax KLabel ::= "_,_"  [assoc unit(.SortList)]  // or `,` or whatever KLabel name we want

A bag also adds `comm` to the list of attributes above.
A set adds `idem` as well.
Internally, the backends with support for associative matching will identify
`` `_,_`(`_,_`(a,b,.SortList(.KList)),`_,_`(c),.SortList(.KList),d) ``
with
`` `_,_`(a,b,c,d) ``.

## Freezers and HOLE

In K, freezers and the HOLE are only naming conventions for certain K labels needed to express evaluation strategies.
Consider, for example, the K syntax declaration

    syntax Exp ::= Exp "+" Exp  [strict(1)]

This is also valid in KORE (and some kompilation stage will expand it appropriately).
Suppose now that one writes the corresponding heating/cooling rules explicitly in K:

    rule E1:Exp + E2:Exp => E1 ~> HOLE + E2 requires notBool(isKResult(E1))
    rule E1:KResult ~> HOLE + E2:Exp => E1 + E2 requires

Translated to KORE, these become:

    syntax KLabel ::= "HOLE+_"
    rule `_+_`(E1,E2) => E1 ~> `HOLE+_`(E2) requires isExp(E1) andBool isExp(E2) andBool notBool(isKResult(E1))
    rule E1 ~> `HOLE+_`(E2) => `_+_`(E1,E2) requires isExp(E1) andBool isExp(E2) andBool isKResult(E1)

## Cells, Configurations, and Configuration Abstraction

Defining configurations, with all the fancy cell attributes and multiplicities, can be easily represented using the basic KORE language.
All we need to do is to introduce some syntax attributes and to establish some conventions about what they mean in terms of configuration building.
We next discuss one such proposal by means of an example configuration.
Consider the most complex configuration that we have in the tutorial, that of typed KOOL:

```
  configuration <T color="red">
                  <threads color="orange">
                    <thread multiplicity="*" color="yellow">
                      <k color="green"> ($PGM:Stmts ~> execute) </k>
                      <br/>
                      <control color="cyan">
                        <fstack color="blue"> .List </fstack>
                        <xstack color="purple"> .List </xstack>
                        <return color="LimeGreen"> void </return>
                        <br/>
                        <crntObj color="Fuchsia">
                           <crntClass> Object </crntClass>
                           <envStack> .List </envStack>
                           <location multiplicity="?"> .K </location>
                        </crntObj>
                      </control>
                      <br/>
                      <env color="violet"> .Map </env>
                      <holds color="black"> .Map </holds>
                      <id color="pink"> 0 </id>
                    </thread>
                  </threads>
                  <br/>
                  <store color="white"> .Map </store>
                  <busy color="cyan">.Set </busy>
                  <terminated color="red"> .Set </terminated>
                  <in color="magenta" stream="stdin"> .List </in>
                  <out color="brown" stream="stdout"> .List </out>
                  <nextLoc color="gray"> 0 </nextLoc>
                  <br/>
                  <classes color="Fuchsia">
                     <class multiplicity="*" color="Fuchsia">
                        <className color="Fuchsia"> Main </className>
                        <extends color="Fuchsia"> Object </extends>
                        <declarations color="Fuchsia"> .K </declarations>
                     </class>
                  </classes>
                </T>
```

Let consider the following "builtin" attributes; we may even change their name to start with `#`:

1. `cell` - this states that the current production is defining a cell.

2. `topcell` - same as above, but the cell is the top cell of the configuration.  Each module has precisely one such top cell, which can be implicit or explicit.  Once a module M1 is imported by another module M2, the topcell of M1 is lost and the new top cell is that of M2.

3. `maincell` - this is the default cell, typically the k cell; but sometimes it may be called `type` if we define a type system, or `code` if we define a code generator, etc.  Anyway, the point is that we need such a cell so we can write rules like `rule I1 + I2 => I1 +Int I2`.

4. `initializer` - this is an attribute that can be associated to precisely one constant of a cell sort, and says how that cell is initialized.

With the above, we can mechanically translate the KOOL configuration above into the following KORE code:

```
syntax TopCell      ::= "<T>" Threads Store Busy Terminated In Out NextLoc Classes "</T>"  [topcell, color="red"]
                      | "initTop"  [initializer]
rule initTop => <T> initThreads initStore initBusy initTerminated initIn initOut initNextLoc initClasses </T>  [structural]

syntax Threads      ::= "<threads>" ThreadBag "<threads>"  [cell, color="orange"]
                      | "initThreads"  [initializer]
rule initThreads => <threads> .ThreadBag </threads>  [structural]

syntax ThreadBag    ::= Thread | ".ThreadBag" | ThreadBag ThreadBag  [assoc, comm, unit(.ThreadBag)]

syntax Thread       ::= "<thread>" KCell Control EnvCell Holds ThreadId "</thread>"  [cell, color="yellow"]
                      | "initThread"  [initializer]
rule initThread => <thread> initKCell initControl initEnvCell initHolds initThreadId </threads>  [structural]

syntax KCell        ::= "<k>" K "</k>"  [maincell, color="green"]
                      | "initKCell"  [initializer]
rule initKCell => <k> ($PGM:Stmts ~> execute) </k>

syntax Control      ::= "<control>" FStack XStack Return CrntObj "</contol>"  [cell, color="cyan"]
                      | "initControl"  [initializer]
rule initControl => <control> initFstack initXStack initReturn initCrntObj </control>  [structural]

syntax FStack       ::= "<fstack>" List "</fstack>"  [cell, color="blue"]
                      | "initFStack"  [initializer]
rule initFStack => <fstack> .List </fstack>  [structural]

syntax XStack       ::= "<xstack>" List "</xstack>"  [cell, color="purple"]
                      | "initXstack"  [initializer]
rule initXStack => <xstack> .List </xstack>  [structural]

syntax Return       ::= "<return>" Type "</return>"  [cell, color="LimeGreen"]
                      | "initReturn"  [initializer]
rule initReturn => <return> void </return>  [structural]

syntax CrntObj      ::= "<crntObj>" CrntClass EnvStack Location "</crntObj>"  [cell, color="Fuchsia"]
                       | "initCrntObj"  [initializer]
rule initCrntObj => <crntObj> initCrntClass initEnvStack initLocation </crntObj>  [structural]

syntax CrntClass    ::= "<crntClass>" Id "</crntClass>"  [cell]
                      | "initCrntClass"  [initializer]
rule initCrntClass => <crntClass> Object </crntClass>  [structural]

syntax EnvStack     ::= "<envStack>" List "</envStack>"  [cell]
                      | "initEnvStack"  [initializer]
rule initEnvStack => <envStack> .List </envStack>  [structural]

syntax Location     ::= "noLocation" | "<location>" K "</location>"     [cell]
                      | "initLocation"  [initializer]
rule initLocation => noLocation  [structural]

syntax EnvCell      ::= "<env>" Map "</env>"  [cell, color="violet"]
                      | "initEnvCell"  [initializer]
rule initEnvCell => <env> .Map </env>  [structural]

syntax Holds        ::= "<holds>" Map "</holds>"  [cell, color="black"]
                      | "initHolds"  [initializer]
rule initHolds => <holds> .Map </holds>  [structural]

syntax ThreadId     ::= "<id>" Int "</id>"  [cell, color="pink"]
                      | "initThreadId"  [initializer]
rule initThreadId => <id> 0 </id>  [structural]

syntax Store        ::= "<store>" Map "</store>"            [cell, color="white"]
                      | "initStore"  [initializer]
rule initStore => <store> .Map </store>  [structural]

syntax Busy         ::= "<busy>" Set "</busy>"              [cell, color="cyan"]
                      | "initBusy"  [initializer]
rule initBusy => <busey> .Set </busy>  [structural]

syntax Terminated   ::= "<terminated>" Set "</terminated>"  [cell, color="red"]
                      | "initTerminated"  [initializer]
rule initTerminated => <terminated> .Set </terminated>  [structural]

syntax In           ::= "<in>" List "</in>"                 [cell, color="magenta", stream="stdin"]
                      | "initIn"  [initializer]
rule initIn => <in> .List </in>  [structural]

syntax Out          ::= "<out>" List "</out>"               [cell, color="brown", stream="stdout"]
                      | "initIn"  [initializer]
rule initIn => <in> .List </in>  [structural]

syntax NextLoc      ::= "<nextLoc>" Int "</nextLoc>"        [cell, color="gray"]
                      | "initNextLoc"  [initializer]
rule initNExtLoc => <nextLoc> 0 </nextLoc>  [structural]

syntax Classes      ::= "<classes>" ClassBag "<classes>"         [cell, color="Fuchsia"]
                      | "initClasses"  [initializer]
rule initClasses => <classes> .ClassBag </classes>  [structural]

syntax ClassBag     ::= Class | ".ClassBag" | ClassBag ClassBag  [assoc, comm, unit(.ClassBag)]

syntax Class        ::= "<class>" ClassName Extends Declarations "</class>"  [cell, color="Fuchsia"]
                      | "initClass"  [initializer]
rule initClass => <class> initClassName initExtends initDeclarations </class>  [structural]

syntax ClassName    ::= "<className>" Id "</className>"          [cell, color="Fuchsia"]
                      | "initClassName"  [initializer]
rule initClassName => <className> Main </className>  [structural]

syntax Extends      ::= "<extends>" Id "</extends>"              [cell, color="Fuchsia"]
                      | "initExtends"  [initializer]
rule initExtends => <classExtends> Object </extends>  [structural]

syntax Declarations ::= "<declarations>" K "</declarations>"     [cell, color="Fuchsia"]
                      | "initDeclarations"  [initializer]
rule initDeclarations => <declarations> .K </declarations>  [structural]
```


# Kuestions

## What does the `token` attribute do?

-- explain `token` used when defining a constant, e.g., `syntax Id ::= "main" [token]`
