# coding
- Use verbose variable names
- Prefix variable names with character that indicates the type. Eg bName, pName and aiName for boolean, pointer and array of integers.
- additional m_ Prefix for members
- Inline simple getters. Simple means that it just and only returns a member variable.
- big O notation in comment on function definition
- initialize members in constructor call
- use asserts
-- the absolute minimum usage is to check function parameters
- Verbosely comment on your code. Always think of an unaware person looking at the code. Can one understand what is going on and why it is done a certain way, the first time one reads the code?
# committing
- do not merge commits into the main branches, which by themselves leave the code broken
- if you work on a large issue, create your own branch
- when you are finished with your implementation squash commits together which belong together
- important! reference resolved issues in the final commit message. make an amendment if you forgot to do that
- keep the commit history on the main branches clean and slim (use rebase merges)
- close issues which are resolved and reference the commit hash if necessary