This document outlines goals and collects bits and pieces of information that might be relevant for HaskForce developers.

Goals
===

The goal for this project is to be a practical tool for Haskell development. GHC extensions are a huge part of getting real work done. High-level design guidelines to keep in mind:

- The IDE must never grind to a halt regardless of user behaviour.

- The IDE should maintain some reasonable functionality even when given flawed input. 

- The IDE should work for real code, including code written with new GHC extensions.

Developer notes
===

Technical Notes Concerning the Goals
---

- Spotting intermittent stalls when they occur is easy but reproducing and tracking them down can be messy. 

- Input robustness means that a bug in the parser causes a local problem but the remainder of the file looks just fine. Defining what "reasonable" means is on the soft side, but testing whether syntax highlighting works for a particular scenario is easy.

- There is a list of popular projects on Hackage that can be used for sampling, and there are probably some prime suspects among the less widely used packages that use almost every extension available.

IDE versus Compilers
----

Compilers take a well-defined input and transform to a well-defined output. The IDE is more of a grey area since input should be treated liberally and the user should get feedback on the parts that don't make sense. The typical scenario for working programmers is probably that they start out with a well-defined and working program and then change it to something that does not parse/type check for a while and then gradually work their way back to a well-defined program with the new functionality incorporated. The exception to this scenario is when there is a refactoring tool that does all the changes in one quick swoop and the program effectively works in every time instant. 

Gathered Implementation Notes
----

(Cut and pasted verbatim from tickets. To be updated.)

- I'm hazy on the importance of the lexer/parser distinction for IntelliJ, and whether Grammar-Kit will automatically extract a lexer that is good for IntelliJ's purposes. The parser of the Erlang plugin (http://ignatov.github.io/intellij-erlang/, https://github.com/ignatov/intellij-erlang/blob/master/grammars/erlang.bnf) seems to have a pretty different structure from ours.

- There are three levels of syntax and error highlighting in IntelliJ (http://confluence.jetbrains.com/display/IDEADEV/Developing+Custom+Language+Plugins+for+IntelliJ+IDEA, under "Syntax Highlighting and Error Highlighting"), one from the lexer, one from the parser and one from a (slow) annotator. My interpretation is that the lexer is the primary guide for syntax highlighting, with later refinements/improvements arriving from the parser and annotation stages. Without context information it is hard to rule out illegal character sequences in Haskell programs since almost any sequence of characters is legal in most parts of a Haskell program, and on a more pragmatic level it is common to use weird symbols for combinators. 

- We should get robustness of syntax highlighting on faulty programs for free since there isn't much the lexer can rule out without context information. The price to pay for the simplicity of syntax highlighting is probably in terms of implementation complexity if we want a more advanced one. 

- There is a nifty "debug" feature described in the Grammar-kit tutorial (https://github.com/JetBrains/Grammar-Kit/blob/master/TUTORIAL.md) that lets you try the grammar and inspect the psi-nodes without having to compile anything.

- Grammar-kit does not like lexer state (https://github.com/JetBrains/Grammar-Kit/issues/15).