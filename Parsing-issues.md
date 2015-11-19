Since we have a new implementation now, based on completely different data structures, we have to take advantage and rethink some of the parsing steps we used in SDF to parse rules.

In the light of some recent bug reports, a few problems have emerged that we haven't really tackled in the old implementation:

1. Unique labels: #1839
Unrelated productions which had the same klabel, collided in the priority/associativity filter. We decided that we want to specify priorities external of blocks of syntax, by specifying tags or klabels: `syntax priority '_*_ > '_+_`. This ended up simplifying the KORE implementation but leaving out this small detail of having unique labels triggered some recurring bugs.

2. Overloaded productions:
[#1827](#1827) (examples of issues in Simple)
[#1772](#1772) (.K .Map .List)

[#1705](#1705) (calculating automatic list subsorts)
[#1707](#1707) (List overloading, modules - again)
[#1733](#1733) (proposed fix for semantic overloaded operators)


3. Revise sort inference: #1587 (TODO)
4. Disambiguation and modularity: #1647 (TODO)
5. Module system and module annotations: https://github.com/kframework/k/wiki/!!!-Module-System
