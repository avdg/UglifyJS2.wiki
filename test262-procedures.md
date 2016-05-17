# Procedures
## Pre checklist

- Checkout latest test262
- Checkout latest UglifyJS2
  - Make sure npm install was being run in the UglifyJS2 directory

Extra tools are on [this repo](https://github.com/avdg/UglifyJSMonitor).

#### Repo's checklist:
* Make sure the repos are checked out on the right branch
* Make sure the latest changes are pulled and merged (with `--ff-only` to prevent branch-offs)

## Run checklist (edit: commands outdated)
- Run `.\tools\packaging\test262.py --command "node <pathTo>\UglifyJS2\tools\ecmaTester.js" [add some words as filter (like 'language')]` and store logs using the `logname=FILE` option
- Run `.\tools\packaging\test262.py --command "node" [add some words as filter (like 'language')]` and store logs for checking results using the `logname=FILE` option
- Run `node <pathTo>\UglifyJS2\tools\ecmaTestProcessor.js [input files] -o [output file]`

Hint: use the `--logname [file]` flag to save the output so there is no need to copy the logs from the console

## Logging checklist
- Log node version, repository checkout hashes. Create readme like https://gist.github.com/avdg/85ddc1e7ed2c6f32987446620fa958f2. All what is in front of the title `Test262 results` is done manual.
- Add logs. They might be edited to exclude full path as we mostly should only care about relative paths.
- Log errors.

# Automized design
(Work in progress - results may vary)

```
testRunner (logging)
| `-- test262Runner
|   `-- test262MinifierRunner or node or other js engine
|
 `--> translate logs into reports
```