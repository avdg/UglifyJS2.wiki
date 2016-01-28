Can be found here: https://github.com/avdg/UglifyJS2/tree/experimenting-pegjs

Note that the current implementation doesn't work at all as it only lacks a complete working grammer file.

The grammer can be found here: https://github.com/avdg/UglifyJS2/blob/experimenting-pegjs/tools/grammar.pegjs.

Note that only the Start rule will output something compatible with UglifyJS's ast tree. All other tree generating code still has to be adapted to UglifyJS and the grammar might need fine tuning to match UglifyJS's specification (like the use of flags, which is accessible from the options variable).