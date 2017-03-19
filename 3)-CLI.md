## `wonder`
```
wonder [--f=path | --e="str"]
```
If no flags are given, then a REPL will open up instead.

Flag|Description
---|---
`f`|Path string. Path to file containing code.
`e`|String. Expression as a string.

## `delishusly`
This is the package manager for Wonder.

Command|Description
---|---
`install <pkg>`|Can take either a registered package name (`delishusly install hello`) or a Github repo URL (`delishusly install https://github.com/molarmanful/wonder-hello`).
`uninstall <pkg>`|Takes the name of the package's `dpm` folder.
`update <pkg>`|Takes the name of the package's `dpm` folder.