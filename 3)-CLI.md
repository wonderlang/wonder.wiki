## `wonder`
```
wonder [path | -e "str"]
```
If no flags or paths are given, then a REPL will open up instead.

Flag|Description
---|---
`e`|String. Expression as a string.

## `delishusly`
This is the package manager for Wonder.

Command|Description
---|---
`install <pkg>`|Can take either a registered package name (`delishusly install hello`) or a Github repo URL (`delishusly install https://github.com/molarmanful/wonder-hello`).
`uninstall <pkg>`|Takes the name of the package's `dpm` folder.
`update <pkg>`|Takes the name of the package's `dpm` folder.