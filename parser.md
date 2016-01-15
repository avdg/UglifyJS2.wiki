Main file structure parser.js:

>* | definitions and is_* functions
>* | number parser
>* | error handling
>* * tokenizer
>* | parser definitions
>* * parser

Parsing a file

```
                   +--------+     +-----------+
 Parser request => | Parser | <=> | Tokenizer |
                   +--------+     +-----------+
                        ||
           output <======/
```