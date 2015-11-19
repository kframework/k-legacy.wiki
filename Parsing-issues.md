Since we have a new implementation now, based on completely different data structures, we have to take advantage and rethink some of the parsing steps we used in SDF to parse rules.

This page tries to reference in a structured way all the issues and wiki pages currently on GitHub related to parsing and modularity:

1. Unique labels: [#1839](http://github.com/kframework/k/issues/1839)
Unrelated productions which had the same klabel, collided in the priority/associativity filter. We decided that we want to specify priorities external of blocks of syntax, by specifying tags or klabels: `syntax priority '_*_ > '_+_`. This ended up simplifying the KORE implementation but leaving out this small detail of having unique labels triggered some recurring bugs.

2. Overloaded productions:
[#1827](http://github.com/kframework/k/issues/1827) (examples of issues in Simple)
[#1772](http://github.com/kframework/k/issues/1772) (.K .Map .List)

[#1705](http://github.com/kframework/k/issues/1705) (calculating automatic list subsorts)
[#1707](http://github.com/kframework/k/issues/1707) (List overloading, modules - again)
[#1733](http://github.com/kframework/k/issues/1733) (proposed fix for semantic overloaded operators)


3. Revise sort inference: [#1587](http://github.com/kframework/k/issues/1587) (TODO)
4. Disambiguation and modularity: [#1647](http://github.com/kframework/k/issues/1647) (TODO)
5. Module system and module annotations: [!!!-Module-System](https://github.com/kframework/k/wiki/!!!-Module-System)
