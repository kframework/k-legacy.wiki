The KIL classes reside in org.kframework.kil and can be divided into three groups:
  * The classes that represent Basic syntax,
  * The classes that represent Concrete syntax, and
  * Other miscellaneous classes.

## Sub-packages
* org.kframework.kil.loader
* org.kframework.kil.matchers
* org.kframework.kil.rewriter
* org.kframework.kil.visitors

## ASTNode

ASTNode is the root of the inheritance hierarchy for most KIL classes.

### Do not inherit from ASTNode
public enum KSort { // missing KResult?
public class KSorts { // should just be toString of KSort
public interface LiterateComment {

ConfigurationNotFound.java extends Exception
ConfigurationNotUnique.java extends Exception
DataStructureSort.java implements serializable

### Misc Classes
Attributes
Attribute
 Location
ParseError // What is this?
Definition

### Discussed elsewhere

The Term class inherits from ASTNode but is discussed in [#Concrete Syntax].

Finally, the following classes inherit from ASTNode but discussed in [#Basic Syntax]
* DefinitionItem
* ModuleItem
* PriorityBlockExtended
* PriorityBlock
* ProductionItem
* Production



## Basic Syntax

In the following "Assoc" is a String that is "left", "right" or "non-assoc".  These 

  * DefinitionItem: An item that goes on the outside
    * Require: A "require String" where String is a file name.  Similar to a C-style '#include'
    * Module: A "module" ... "endmodule" or "interface ... end interface"
    * LiterateDefinitionComment: A comment outside any particular module

  * ModuleItem: A clause that goes in a module
    * Import: An "import String" where String is a module name
    * LiterateModuleComment: A comment inside a module.
    * StringSentence: A rule, context, or configuration that has not been parsed by the concrete parser yet.
    * PriorityExtended: A "syntax priorities List{PriorityBlockExtended, ">"}"
    * PriorityExtendedAssoc: A "syntax Assoc List{KLabelConstant, " "}"
    * Restrictions: A "syntax restrictions Sort -/- String" or a "syntax restrictions Terminal -/- String".  The String is a "." separated sequence of character classes.
    * Syntax: A "syntax Sort ::= List{PriorityBlock, ">"}"

The following are all related to "syntax" declarations.

  * PriorityBlockExtended: A "Assoc List{KLabelConstant, " "}"
  * PriorityBlock: A "Assoc: List{Production, "|"}"
  * Production: A "List{ProductionItem, " "}".  A "syntax" production.  Also contains Strings for the names of the Sort and Module the Production belongs to.
  * ProductionItem: An atomic item in a syntax production
    * Terminal: A literal string in a production.  A fixed, constant terminal.
    * Lexical: A "Lexical{String}" or a "Token{String}".  A non-constant terminal.  The String is a regex.  Contains a String for follow restricts when a "Token".
    * Sort: A named non-terminal in a production.  NOTE: This is abused in non-productions to just refer to a specific sort.
    * UserList: A "List{Sort, String}" or a "NeList{Sort, String}".

## Concrete Syntax

### Sentences

Extends ModuleItem, but considered the domain of Concrete Syntax (for now).  (It would be nice to fix this.)

Sentence.java
* Configuration.java
* Context.java
* Rule.java  // why does this have builtinLookups in it?


### Terms

Term.java

Variable and Ambiguity cause problems

* BackendTerm
* Bracket
* Builtin
  * FloatBuiltin.java (Why not under Token like the other "*Builtin"?)
* BuiltinLookup
  * ListLookup.java
  * MapLookup.java
  * SetLookup.java
* Cast
* Cell
* CollectionItem
  * BagItem
  * ListItem.java
  * MapItem.java
  * SetItem.java
* Collection
  There how does this differ from CollectionBuiltin?
  * Ambiguity
  * Bag
  * KList.java
  * KSequence.java
  * List.java
  * Map.java
  * Set.java
* Constant
* DataStructureBuiltin
  * MapBuiltin.java (why not under CollectionBuiltin?)
  * CollectionBuiltin.java
    * ListBuiltin.java
    * SetBuiltin.java
* Empty
  * ListTerminator.java
* FreezerHole
* Freezer
* Hole
* KApp
* KInjectedLabel
  * FreezerLabel.java
* KLabel
  * KLabelConstant.java
  * Token
    * BoolBuiltin
    * GenericToken.java
    * IntBuiltin.java
    * StringBuiltin.java
* ListUpdate
* MapUpdate
* Rewrite
* SetUpdate
* TermComment
* TermCons
* Variable
