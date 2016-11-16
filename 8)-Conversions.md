##From Number
- To string: Enclose with strings.
- To list: Split into individual digits.
- To boolean: Make 0 false, and anything else true.

##From String
- To number: Attempt to parse as number; otherwise, get the sum of the codepoints in the string.
- To list: Split into individual characters.
- To boolean: Make strings of length 0 false, and anything else true.

##From List
- To string: Return `[ls n]`, where `n` is the length of the list.
- To number: Return the length of the list.
- To boolean: Make lists of length 0 false, and anything else true.

##From Boolean
- To string: Enclose with strings.
- To number: Make false 0, and true 1.