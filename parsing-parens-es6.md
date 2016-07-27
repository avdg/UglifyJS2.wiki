# Uglify Implementation status:
- [ ] Separate arrayFunction and parameters parsing
- [ ] Fix https://github.com/mishoo/UglifyJS2/commit/32f76f7ff89592e2dcb8cfa66d3ee1f95ae78d12 (replace destructuring to binding pattern)
- [ ] Limit use of `params_or_seq` to parsing arrowParameter, redirect to parameters directly for functions, generators, etc...

# Examination of the use of destructuring:

## Examples

### Assignment pattern (destructuring), binding element, structural literals

Assignment pattern:
```js
// Create variable test, assign from foo in object from the first element in an array
var [{foo: test}] = [{foo: "test123"}];
console.log(test);
```
Binding element:
```js
var foo = function([a, b, c]){
    return a + b + c
};
foo([1, 2, 3]);
```
Structural literal (objects, array):
```js
var foo = [1, 2, {value: 3}];
```
Structural literal as call arguments (same as above but in a parameter to call a function)
```js
var foo = function() {
    console.log(arguments);
}
foo([1, 2, {value: 3}]);
```

### Destructuring vs binding

Assignment in pattern
```js
// Yes, allowed in destructuring
{a = 9} = {}; // a is simply 9

// Yes, allowed in parameters
var foo = function({a = 9} = {}) {
    console.log(a);
}
foo({a: 3}); // 3
foo(123, {a: 3}) // 9
```

Properties in object pattern (different?)
```js
// Allowed syntax in destructuring
{a} = {undefined};
// assignmentElement -> leftHandSideExpression -> NewExpression -> MemberExpression -> PrimaryExpression -> RegularExpressionLiteral
// Oddly not supported in browsers?
// Ah... https://tc39.github.io/ecma262/#sec-static-semantics-static-semantics-isdestructuring
{a: /* assignmentElement, which is a leftHandSideExpression is accepted */ /foo/} = undefined;

// Allowed syntax in parameters
var foo = function({a}) {
    return a;
}
foo({a: 1}); // 1
foo(); // Uncaught TypeError: Cannot match against 'undefined' or 'null'.

var bar = function({a: /* must be BindingElement */ a}) {
    console.log(a);
}
bar({a: 3}); // 3
bar(); // Uncaught TypeError: Cannot match against 'undefined' or 'null'.
```

**Edit**: the current conclusion I have (which I still hold as hypotheses) is that the structure is the same, with exception of the expected nested structure. BindingElements expects BindingElements as being nested, while destructuring accepts a restricted set of assignElement (although not clearly defined in the tokenizer rules) allowing objects to have properties (which I also didn't test).

## Spec (draft)
There are 2 types of destructuring:

- **LeftHandSideExpression** (also used as parameters in **Arguments** ) **(AssignmentPattern)**
- Usage in parameters **(BindingPattern/BindingElement)**

There are several usages that require the use of _{Symbol}[Many semicolons]{Symbol}_

- **`{`** For **ObjectAssignementPattern** , **ObjectLiteral** , **ObjectBindingPattern**  **and**  **ClassBody**
- **`[`** For **ArrayAssignmentPattern** , **ArrayLiteral** and **ArrayBindingPattern**
- **`(`** For **Arguments** and and some statement-like expressions, functions and methods. This includes **FunctionDeclaration** , **GeneratorFunction** , **MethodDefinition** , **GeneratorMethod** , Catch ( **CatchParameter** ). There are also **IfStatement** , ElseIfStatement (actually this is defined as a **IfStatement** followed by `else` and then tailing with an **IfStatement** statement), **SwitchStatement** , **ForDeclaration**, **WithStatement**, **WhileStatement** or **DoWhileStatement**.
- However, they all have different expectations. So code has to adapt to it.
- Some might only accept spread in the last parameter (Anything parameter dependent)
- Arrays tend to allow optional semicolons and spread everywhere as long as the previous rule hasn't been offended
- Objects can have property followed by `:`, a lonely identifier, or an identifier with an assignment or even a **ComputedPropertyName** followed by a `:`.
- **ObjectLiterals** can accept **MethodDefinitions**
- **CoverParenthesizedExpressionAndArrowParameterList** accepts expressions instead of parameters. While **Arguments** accepts **assignmentExpressions**.

## Procedures to parse a EnclosedList surrounded by `{`, `(` or `[`

- Let opening be a `{`, `[`, `(`
- Let context be **AssignmentPattern**, **Literal**, **BindingPattern**, **BindingList**, **CoverParenthesizedExpressionAndArrowParameterList** or **Arguments**
- Let `result` be an empty array (for now)

### Parsing

1. If next character is a matching closing pair, return `result`
2. Any array bracket should accept extra elisions (**elisions**)
3. If bracket is `(` and next token is not `)`
  1. If context is **CoverParenthesizedExpressionAndParameter**
    1. If first token is an expand, expect a **BindingIdentifier** or **BindingPattern** to be added to result. Return `result`.
    2. Otherwise expect an **Expression**. Add this to result. If **elision** is found, repeat this step.
    3. If an **elision** is found after an **expression** followed by an expand operator (**punctuator**), expect a **BindingIdentifier** or **BindingPattern** to be added to result in a expand node. No **elision** or parameter (**formalParameter**) is allowed after this.
    4. Expect `)`. Return `result`.
  2. If context is **Arguments**
    1. If first token is an expand, expect **AssignmentExpression**, add to `result` and return `result`.
    2. Otherwise expect **AssignmentExpression**. Add this to results. If elision is found, repeat this step.
    3. Last parameter is allowed to have an expand operator(**punctuator**) followed by an **AssignmentExpression**.
    4. Expect `)`. Return `result`.
  3. If context is **IfStatement**, **Switch**, **Witch**, **While** or **DoWhileStatement**, parse **Expression** and return that **Expression**.
  4. If context is **ForStatement** parse **ForStatement** and return (there apply custom rules outside context of this document).
  5. If context is statement-like and not one from above, attempt **BindingPattern**, parse a single **BindingPattern** and return the **BindingPattern**. Expect `)`. Return `result`.
  6. If context is statement-like but not **CatchParameter**, attempt **BindingList**, accept a list containing **BindingPattern** and add to `result`. Expect `)`. Return `result`.
  7. Throw error if above steps didn't work out.
4. If bracket is [and next token is not] **TODO REVIEW**
  1. An **elision** is accepted at any position in any quantity.
  2. If context is **ArrayLiteral**, spread (**punctuator**) can be accepted as any argument.
  3. If context is not **ArrayLiteral**, spread (**punctuator**) must be the last argument.
  4. Parsing of spread depends on context:
    1. Spread must be **BindingPattern** or **BindingIdentifier** if context is **BindingPattern** or **BindingList**.
    2. Spread must be **LeftHandsideExpression** (**DestructuringAssignmentTarget**) if context is **AssignmentPattern**.
  5. If a spread expand (**punctuator**) is found (within constraints of above rules), add to `result`, if spread may only occur at the end, go to last step, otherwise, go to the first step.
  6. Depending on context, every element may accept and add to result: **TODO this is wrong**
    1. In context BindingPattern or BindingList: BindingList.
    2. In context AssignmentPattern: AssignmentElement.
  7. Expect `)`. Return `result`.
5. If bracket is { and next token is not } **TODO finish – lacks getters and setters**
  1. If context is ObjectLiteral or classBody, it is allowed to have MethodDefinition as property
  2. A classBody may have the word `static` followed by a MethodDefinition
  3. If a MethodDefinition is allowed, it has to follow these conditions to confirm we have to deal with a methodDefinition:
    1. token is a propertyName (in classes this may occur after `static`)
    2. If that identifier is `get` or `set`, an propertyName may follow
    3. Token afterwards must be `(`
    4. (Follow MethodDefinition procedures, go back to ObjectLiteral or classBody parsing mode afterwards)
  4. If next token is [, expect computedPropertyName `:` AssignmentExpression
  5. If next token is a LiteralPropertyName followed by `:`, expect AssignmentExpression following it.
  6. If next token is a IdentifierReference and followed by `=`, expect AssignmentExpression following it.
  7. If next token is a IdentifierReference not followed by `:` or `=`, then it is a self-referring variable. Key equals variable name, value equals variable content.
6. Return empty array as token value.