**NOTE 1:** Extending `cm` is rather risky and should only be used sparingly. `js` is an extremely powerful function that can potentially ruin the interpreter (or, even worse, your computer). Only do this if you know very well what you're doing - otherwise, sticking with pure Wonder will keep things just fine.

**NOTE 2:** These techniques also apply to `vs` and other interpreter structures.

Making new built-in functions is much easier with the `js` function. `js` executes within the context of the interpreter itself, so Javascript code executed by `js` has full access to interpreter functions.

To start, you should familiarize yourself with the Wonder source code (especially `interpreter.js` and `wonder.pegjs`). This is pretty good for learning how Wonder works and will give you a wider range of options for your builtins. However, the code is not too readable as of now, so good luck 😬

## Small Example
Assumes that all of these files (except for `usage.wr`) are contained in a package called `x`.
### pkg
```
x.wr
```
### x.wr
```
js rf js "__dirname+'/wpm/x/x.js'"
```
It's cleaner to keep the Javascript in a separate file to avoid any backslash-escaping issues.
### x.js
```
cm.test=x=>str("Test passed!")
```
### usage.wr
```
pkg "x"; test ()
```
This should return `"Test passed!"`