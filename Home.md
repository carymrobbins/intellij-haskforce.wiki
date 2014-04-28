Goals
===

The goal for this project is to be a practical tool for Haskell development. GHC extensions are a huge part of getting real work done. High-level design guidelines to keep in mind:

- The IDE must never grind to a halt regardless of user behaviour.

- The IDE should maintain some reasonable functionality even when given flawed input. 

- The IDE should work for real code, including code written with new GHC extensions.

Developer content is currently in https://github.com/carymrobbins/intellij-haskforce/wiki/HaskForce-Documentation.