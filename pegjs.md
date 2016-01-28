Can be found here: https://github.com/avdg/UglifyJS2/tree/experimenting-pegjs

Note that the current implementation doesn't work at all as it only lacks a complete working grammer file.

The grammer can be found here: https://github.com/avdg/UglifyJS2/blob/experimenting-pegjs/tools/grammar.pegjs.

Note that only the Start rule will output something compatible with UglifyJS's ast tree. All other tree generating code still has to be adapted to UglifyJS and the grammar might need fine tuning to match UglifyJS's specification (like the use of flags, which is accessible from the options variable).

# Issues
The lexical grammar of ES6 contains some parameterized/conditioned parsing, which pegjs doesn't support out of the box unless with doing some grammar hacks (js code in grammer is possible, but to me unclear to which extend) or the use of plugins.

Also even though parsing the language is quite fast, processing output with that grammar seems to be slow, this might be due to unoptimized generated code but this need to be investigated more deeply.

Last but not least and something non pegjs related. The grammar of es6 is quiten extensive already, making it take a lot of effort to implement such a language anyway. There are many things that can go wrong even when implementation becomes the easier part.