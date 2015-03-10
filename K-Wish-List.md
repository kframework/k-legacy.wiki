This page is a list of features that K users wish K to have...
### Builtin counter to Count how many transitions happened up until the current configuration
### Configurable threads cells (and other multiples alike) sorting in krun Output 
(Currently threads are sorted by alphabetical order of the contents of the the first cells in it, usually K cell, but users might want it to be ordered differently)
* Dwight: If the thread ID cell is placed before the K cell within the thread cell,
it should sort alphabetically by the thread ID.
* Grigore: It would be good eventually to allow people to reorder the solutions based on various options they care about, without having to modify the configuration.

### LTL model checking: is it mandatory to change the syntax to include labels and to define equality functions and other atomic propositions
* Dorel: The LTL model checker (that used in Cink) works only with the Maude backend (no longer available in the last version).
Generally, the property language (here the language for atomic propositions) is distinct from the programming language. In oder to check the properties, you need both languages. Moreover, the satisfaction relation between configurations and the atomic propositions must be defined. The satisfaction relation is given as C |=Ltl At and says that the atomic proposition At holds for the configuration C (it is the labelling function in terms of Kripke structures).( _ |=Ltl _ is implemented as a function Bag X Prop -> Bool .)
These two components MUST be sent to the Maude LTL model-checker by the backend tool. But no need to change configuration.
In my opinion, these two components are required by any LTL model-checker built for K definitions.
The labels are required only if you want to have an atomic proposition saying "the execution of the program reached the statement with the label L". 