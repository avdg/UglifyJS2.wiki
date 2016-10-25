Scope of variables in an ast is figured out when calling `figure_out_scope` on the ast.

While walking over the tree, the scope resolver has 2 main states:

- Global state, which also keeps track of the active node in current scope stack.
- State stored in ast node

## figure_out_scope internals

Scope handling:

- `scope`: stores current block scope
- `defun`: stores current function scope
- `nesting`: nesting level, increases by every scope it enters, lowers by every scope it leaves

- `labels`: stores all used labels


Pass 1:
- Every scope influencing node will update the scope, this means functions will increase defun lvls, block scoping will increase scoping
- Every declared variable will be registered
- Labels will be tracked
- Every symbol will be given a reference to its current scope

Pass 2:
- Because pass 1 registered all declared variables, globals will be detected by this pass