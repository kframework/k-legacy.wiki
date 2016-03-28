## literature review

### Compiler Testing (syntax based)
[The automated generation of test cases for compilers](http://onlinelibrary.wiley.com/doi/10.1002/stvr.4370040204/pdf)
Burgess, C. J. (1994), 'The Automated Generation of Test Cases for Compilers.', Softw. Test., Verif. Reliab. 4 (2) , 81-99 .

Survey automatic test case generation for compilers, may want to read this first.

[Compiler test case generation methods: a survey and assessment](http://www.sciencedirect.com/science/article/pii/S0950584997000177)
Boujarwah, A. S. & Saleh, K. (1997), 'Compiler test case generation methods: a survey and assessment.', Information & Software Technology 39 (9) , 617-625 .

Survey to assess and compare various compiler testing techniques, may want to read this first.

[Automatic generation of test cases](http://dl.acm.org/citation.cfm?id=1663480)
Hanford, K. V. (1970), 'Automatic Generation of Test Cases.', IBM Systems Journal 9 (4) , 242-257 .

"syntax machine": a program for automatically generating syntactically correct programs (test cases) for checking compiler front ends.

[An Automatic Generator for Compiler Testing](http://dl.acm.org/citation.cfm?id=1313649)
Bazzichi, F. & Spadafora, I. (1982), 'An Automatic Generator for Compiler Testing', Institute of Electrical and Electronics Engineers. Transactions on Software Engineering SE--8 (4) , 343--353 .

Tests generator automatically generate compatible programs to test compilers, the generator is driven by a tabular description of the source language.

[Testing syntax and semantic coverage of Java language compilers](http://www.isc.ku.edu.kw/drjehad/testing%20compilers.pdf)
Boujarwah, A. S.; Saleh, K. & Al-Dallal, J. (1999), 'Testing Syntax and Semantic Coverage of Java Language Compilers.', Information & Software Technology 41 (1) , 15-28 .

Algorithm and tool to automate the generation of test cases to check the language syntax; heuristic approach to cover language semantics.

[Testing an optimising compiler by generating random lambda terms](http://www.cs.tufts.edu/~nr/cs257/archive/koen-claessen/icsews11astfull-24-palka.pdf)
Palka, M. H.; Claessen, K.; Russo, A. & Hughes, J. (2011), Testing an optimising compiler by generating random lambda terms., in Antonia Bertolino; Howard Foster & J. Jenny Li, ed., 'AST' , ACM, , pp. 91-97 .

This paper considers random testing of a compiler, using randomly generated programs as inputs, and comparing their behaviour with and without optimisation. 

[Compiler Validation via Equivalence Modulo Inputs](http://vuminhle.com/pdf/pldi14-emi.pdf)
Le, V.; Afshari, M. & Su, Z. (2014), Compiler validation via equivalence modulo inputs., in Michael F. P. O'Boyle & Keshav Pingali, ed., 'PLDI' , ACM, , pp. 25 .

Exploit the close interplay between (1) dynamically
executing a program on some test inputs and (2) statically compiling
the program to work on all possible inputs
### Narrowing based test case generation

[Maude manual on Narrowing](http://maude.cs.uiuc.edu/maude2-manual/html/maude-manualch16.html)

needed narrowing http://dl.acm.org/citation.cfm?id=347484&CFID=765624448&CFTOKEN=91239942

Haskell http://dl.acm.org/citation.cfm?id=2001465&CFID=765624448&CFTOKEN=91239942

Maude http://maude.sip.ucm.es/testing/wrla12.pdf http://maude.sip.ucm.es/~adrian/files/testICTAC12.pdf

Glass-box http://www-ps.informatik.uni-kiel.de/~sebf/data/pub/ppdp07.pdf

Learning-based http://kth.diva-portal.org/smash/get/diva2:442577/FULLTEXT01.pdf

Isabelle (comparison, not using narrowing) http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.229.1307&rep=rep1&type=pdf 


### Program Synthesis
[Dimensions in program synthesis](http://research.microsoft.com/en-us/um/people/sumitg/pubs/ppdp10-synthesis.pdf)
Gulwani, S. (2010), Dimensions in program synthesis., in Temur Kutsia; Wolfgang Schreiner & Maribel Fernández, ed., 'PPDP' , ACM, , pp. 13-24 .

Three key dimensions in program synthesis:
expression of user intent, space of programs over which to search,
and the search technique.

### Other
[Reducing the Cost of Grammar-Based Testing Using Pattern Coverage](http://homepages.cwi.nl/~jurgenv/papers/ICTSS2015.pdf)
Hentz, C.; Vinju, J. J. & Moreira, A. M. (2015), Reducing the Cost of Grammar-Based Testing Using Pattern Coverage., in Khaled El-Fakih; Gerassimos D. Barlas & Nina Yevtushenko, ed., 'ICTSS' , Springer, , pp. 71-85 .

Extract information from the patterns in the code of meta programs to guide the sentence generation process.