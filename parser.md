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

### Responsibilities

(Needs further research/documentation)