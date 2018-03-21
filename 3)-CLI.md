## `wonder`
```
wonder [path | --e "str" | --tk num| --expr bool]
```
If no flags or paths are given, then a REPL will open up instead.

Flag|Description
---|---
`e`|String, optional. Expression as a string.
`tk`|Number, default 500. Maximum amount of list items to display in formatted output; items after the number will be replaced with `...`.
`expr`|Boolean, default true. Whether to display the last evaluated result of the program.

## `delishusly`
This is the package manager for Wonder.

Command|Description
---|---
`install <pkg>`|Can take either a registered package name (`delishusly install hello`) or a Github repo URL (`delishusly install https://github.com/molarmanful/wonder-hello`).
`uninstall <pkg>`|Takes the name of the package's `dpm` folder.
`update <pkg>`|Takes the name of the package's `dpm` folder.