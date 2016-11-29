All escape codes are prefixed with a `#`. To escape a code, just add another `#` in front of the `#` (ex.: `##e` vs. `#e`).

Valid escape codes to use:

- `#uXXXX`: Replaces the escape code with a Unicode char designated by its hex code.
- `#u{X...}`: Takes up to 6 hex chars and replaces the escape code with a Unicode char designated by the hex chars.
- `#n`: Newline.
- `#r`: Carriage return.
- `#t`: Tab.
- `#v`: Vertical tab.
- `#e`: Escape.
- `#a`: Alert.