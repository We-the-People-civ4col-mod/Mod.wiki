# coding
- VERBOSELY COMMENT ON YOUR CODE! This is most likely the most important coding guideline in a project with various teammembers, who join and leave at random and don't know each other. Always think of a person, reading your section of the code the first time. Can it immediately understand what the code does and why it is done that way from the code and the comments alone?
- Try to write code, which doesn't need comments if possible. Function names can be self explanatory while more hidden implementation issues needs to be commented. This is particularly true for interactions with the EXE, which has a whole lot of hidden undocumented requirements, which we discover one by one when we fail to meet such requirements and introduce a bug that way.

- Use verbose variable names
- Prefix variable names with character that indicates the type. Eg bName, pName and aiName for boolean, pointer and array of integers.
- additional m_ Prefix for members
- Inline simple getters. Simple means that it just and only returns a member variable.
- big O notation in comment on function definition
- initialize members in constructor call
- use pointers if value can be NULL, otherwise use references
-- never assume a pointer isn't NULL without explicitly testing it
- use asserts
-- the absolute minimum usage is to check function parameters

# committing
- do not merge commits into the main branches, which by themselves leave the code broken
- if you work on a large issue, create your own branch
- when you are finished with your implementation squash commits together which belong together
- important! reference resolved issues in the final commit message. make an amendment if you forgot to do that
- keep the commit history on the main branches clean and slim (use rebase merges)
- close issues which are resolved and reference the commit hash if necessary