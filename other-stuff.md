## TODO
- Throw UglifyJS through http://jscc.info/

## Possible optimizations
* Opportunities to omit semicolon after do...while statement
  - Browser test cases http://avdg.github.io/badJS2.html and http://avdg.github.io/badJS2.html
  - Proof (as of https://github.com/avdg/avdg.github.com/tree/c5919797ce936cba92a8a05959f539f2c472964f) http://browsershots.org/http://avdg.github.io/badJS2.html
* Opportunity to drop do...while loop when condition is guaranteed to be false
* Source maps exceptions filter are done using arrays instead of hash tables (gain?)