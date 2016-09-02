## TODO
- Cost indexing (in all its meanings, especially recursion)
- Throw UglifyJS through http://jscc.info/
- Throw UglifyJS through flame charts for long tests
- Have bench suits for known hard problems
- Fix mishoo/UglifyJS2#1234

## Bugs
- https://github.com/mishoo/UglifyJS2/issues/664
- comments option in output.js might not support 2nd parameter for functions (that passes type of comment)
  * Also see https://github.com/gruntjs/grunt-contrib-uglify/issues/384
- https://github.com/mishoo/UglifyJS2/issues/1065 Printing code isn't state mutable free. Doing multiple prints may cause undefined behavior
- https://github.com/mishoo/UglifyJS2/issues/409 Due to browser compatibility ie8 and older

## Possible optimizations
> Note: These tasks are pretty small but are not being worked on as other stuff have more priority. The only work being done is all about collecting information.

* Opportunities to omit semicolon after do...while statement
  - Browser test cases http://avdg.github.io/badJS2.html and http://avdg.github.io/badJS2.html
  - Proof (as of https://github.com/avdg/avdg.github.com/tree/c5919797ce936cba92a8a05959f539f2c472964f) http://browsershots.org/http://avdg.github.io/badJS2.html
  - Watch for `continue` and `break` statements though
* Opportunity to drop do...while loop when condition is guaranteed to be false
* Source maps exceptions filter are done using arrays instead of hash tables (https://github.com/mishoo/UglifyJS2/blob/fe4e9f9d97dcc6594a8fc49e04630aa619ff1866/lib/scope.js#L358 - no benchmarks yet)
* https://github.com/mishoo/UglifyJS2/issues/511 has some nice test cases to try out
* https://github.com/mishoo/UglifyJS2/issues/512 requests to optimize `return undefined`
* `3 * a * 5` could be rewritten as `3 * 5 * a` and also be simplified to `15 * a`
* `var result = evaluateAlwaysToTrue() ? "yes" : "no";` may be transformed to `var result = evaluateAlwaysToTrue() && "yes";`

## Possible improvements
* Add Uglify.minify to --self builds https://github.com/mishoo/UglifyJS2/issues/67
* Convert const to var to support older (especially ie) browsers https://github.com/mishoo/UglifyJS2/issues/133
* Replace multiple occurances of long strings with variables https://twitter.com/mathias/status/734168515310194688

## ES 6
* Arrow functions don't have their own arguments/this in their scope (see AST_Lambda.prototype.init_scope_vars definition in libs/scope.js)

## Grunt-contrib-uglify
* Still need to be investigated how to improve compatibility between uglify and grunt-contrib-uglify (and other tools) to reduce code duplication

## Issues that can be closed
- https://github.com/mishoo/UglifyJS2/issues/705
- https://github.com/mishoo/UglifyJS2/issues/465 (after solving some communication problems)

## Issues that might be closed
- https://github.com/gruntjs/grunt-contrib-uglify/issues/213