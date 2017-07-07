## Editor Support
To make life easier for everyone, we will try to keep an updated list of plugins, modes, bundles, etc. for various editors. These are not part of the Calvin project, but provided by third parties. If your favorite editor is not listed below, consider taking the plunge and providing support for it.

### TextMate 2 (Mac OS X)
There is a relatively mature [CalvinScript.tmbundle][1] available for [TextMate][2]. It provides a number of useful tricks, including

- Syntax highlighting
- Syntax checking (via Calvin's `cscompile` tool)
- Documentation for actors (via Calvin's `csdocs` tool)
- Running CalvinScripts inside TextMate, or in a terminal
- Rendering a flow graph representation of a script (via Calvin's `csviz` tool)
- Context sensitive tab-completion (beta)


### SublimeText (Mac OS X, Windows and Linux)
While there is no proper package for [SublimeText][3], the syntax definition file, `CalvinScript.tmLanguage`, from the TextMate bundle should work with SublimeText. 

### Atom (Mac OS X, Windows and Linux)
Language definitions for CalvinScript and an optional custom theme (Northernlights) with support for all scopes used are available for [download][4]. Use `apm link` to install, see Atom documentation for details.


[1]: https://github.com/persquare/CalvinScript.tmbundle
[2]: http://macromates.com
[3]: http://www.sublimetext.com
[4]: files/AtomPkgs.zip