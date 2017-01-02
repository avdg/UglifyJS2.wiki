### Main file structure parser.js

>* | definitions and is_* functions
>* | number parser
>* | error handling
>* * tokenizer
>* | parser definitions
>* * parser

Note that parser definition have access to state S, which can be altered by calling by functions like next(), forward(), start_token(), token(), skip_line_comment(), skip_multiline_comment(). When the parser initiates, the state is set by calling next() once.

### Parsing a file

```
                   +--------+       +-----------+
 Parser request => | Parser | <===> | Tokenizer |
                   |        |  API  |           |
                   | Glues  |       | Read code |
                   | chunks |       | in chunks |
                   | in ast |       | (tokens)  |
                   +--------+       +-----------+
                        ||
           output <======/
```

A tokenizer has a set of rules to parse a file. It always read a file from begin to end.

In some simple programming languages, it might be as simple as long as it sees a letter and stop when it sees a space.

Javascript is a bit more complicated. But it knows what it could be, by simply looking up the meaning of the symbol it is looking at.

Every symbol in javascript has a meaning, telling the tokenizer what it should try to read. Once it has been read, it can wait. The result of what has been read is a token. And that token is ready for the parser to read it.

Once the parser has processed the token. It can instruct the tokenizer to find the next token. Until the tokenizer hits the end of the file.

### Responsibilities

`utf-8/utf-16/ucs-2 stream >>=={ Tokenizer }==>> Tokens >>=={ Parser }==>> Ast`

### Uglify harmony parser vs harmony spec

|         Uglify         |         harmony         |                                           |
|------------------------|-------------------------|-------------------------------------------|
| statement              | statement               |                                           |
| simple_statement       | primary expression      | Note: simple_statement wraps expression   |
| expression             | primary expression      |                                           |
| maybe_assign           | assignment expression   |                                           |
| maybe_conditional      | conditional expression  | Note: Chains to multiplicative expression |
| expr_op(s)             | (operator expressions)  |                                           |
| maybe_unary            | unary expression        | Note: and harmony update expression       |
| expr_atom              | ???                     |                                           |
| subscripts             | call expression (suffix)|                                           |

### Tokens

See https://avdg.github.io/ecmascript.html

Some references on the naming of stuff:
- PrimaryExpression: a literal like "string", a number (123, 0x123, 0123, 0b1010011)
- AssignmentExpression: Something like `foo = 123 + 345`, but `123 + 345` is an assignmentExpression too (after a lefthandside expression with a `=`).
- Statement: everything that can be followed by a `;` or involves block statements which aren't functions/classes/modules.
- UpdateExpression have ++ an -- before or after a lefthandside expression or unary expression.
- UnaryExpression can be an updateExpression or contain `delete` `void` `typeof` `+` `-` `~` `!` followed by an unary expression (and thus compared with updateExpression, can have some sort of 'recursion')