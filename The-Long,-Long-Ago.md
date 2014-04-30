The intention of this discussion is to provide the reader with an overview of the original design and early history of HaskForce.

The initial development began by learning from the [Custom Language Plugin wiki entry](http://confluence.jetbrains.com/display/IDEADEV/Developing+Custom+Language+Plugins+for+IntelliJ+IDEA) and the  awesome [intellij-erlang project](https://github.com/ignatov/intellij-erlang).

### [HaskellSyntaxHighlighter](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/highlighting/HaskellSyntaxHighlighter.java)

This class handles the first-pass of syntax highlighting.  The class is mostly an overly-verbose set of key-value pairs mapping `HaskellTypes` to `TextAttributesKey[]` via the `getTokenHighlights()` method.  As the name suggest, this is only useful for token-level highlighting.  To perform syntax highlighting on groups of tokens, we have to go a different route.

### [HaskellAnnotator](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/HaskellAnnotator.java)

This came from the need to highlight elements at the rule level.  My [question on Stack Overflow](http://stackoverflow.com/questions/20897163/bnf-rule-syntax-highlighting-for-custom-language) documents the exact issue I was trying to solve, albeit with a simplified example.  A good example of where this is useful is the `ncomment` rule.  It consists of tokens and sub-rules, so it's not able to be highlighted directly with the `HaskellSyntaxHighlighter`.

### [HaskellColorSettingsPage](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/HaskellAnnotator.java)

This class gives the user the ability to override color settings from `HaskellSyntaxHighlighter`.  However, I'm not very happy with the implementation of `getDemoText()`.  You have to mix in psuedo-XML into a code snippet inside of a string.  It seems there should be a better way to do this.  You can see that [intellij-erlang does the same thing](https://github.com/ignatov/intellij-erlang/blob/master/src/org/intellij/erlang/editor/ErlangColorSettingsPage.java), so I'm not sure if it is actually possible.  One would think that it should be able to provide the same syntax highlighting inside of this configuration.  Maybe there is something I am missing.  Alternatively, we could define a method that reads in an example file, applies the XML based on the syntax highlighter and annotator, then returns a string, but that seems like a ridiculous amount of work for little gain.

### [HaskellModuleType](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/HaskellModuleType.java), [HaskellModuleBuilder](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/HaskellModuleBuilder.java), [HaskellSdkType](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/HaskellSdkType.java)

This class simply gives us the ability to create a Haskell project.  This has a few dependencies, though.  In order to define `HaskellModuleType`, which extends `ModuleType`, we must also define `HaskellModuleBuilder` for `HaskellModuleType.createModuleBuilder()`, which then requires us to define `HaskellSdkType` to handle `HaskellModuleBuilder.isSuitableSdkType`.  This means that we ended up with a pretty lame SDK implementation, which is proposed to be fixed by [issue #8](https://github.com/carymrobbins/intellij-haskforce/issues/8) (branch [add-sdk](https://github.com/carymrobbins/intellij-haskforce/tree/add-sdk)).


### [CreateHaskellFileAction](https://github.com/carymrobbins/intellij-haskforce/blob/master/src/com/haskforce/actions/CreateHaskellFileAction.java)

Now that we can create Haskell projects, we need to be able to create Haskell modules.  This class provides that functionality within the IDE.  One nice thing about this is that we can define different types of Haskell modules, each with their own template (defined in `resources/fileTemplates/internal`).  For now, I've simply defined the "Empty module" create action along with a corresponding template to give you a nice `module ${NAME} where` on the first line.  The `CreateHaskellFileAction` also allows you to do name validation to ensure the user is creating a valid Haskell module name.  It is annoying, however, that it will complain that `Foo.hs` is not a valid Haskell module name.  It is looking for just `Foo`; really, we should be able to make it smarter.