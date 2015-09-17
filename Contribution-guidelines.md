# Quality has highest priority

## Write readable code
Developers spend about 25% writing code, but 75% reading it. Writing readable code saves a lot of time.
* Keep the coding style consistent
* Prefer long, unambiguous names over short names
* Prefer slower but readable code over short but hard to read code
* Every character matters; If a character is superfluous, remove it, if it is missing, add it.

## Chose quality over quantity
While quick and dirty implementations may save time in the short run, they will cost more in the long run.
* "Quick and dirty" is never an option, there is only "clean and solid"
* Always mark temporary or unfinished solutions using either `TODO` or `FIXME` with an explaining comment
  * Use `FIXME` for code is wrong or missing
  * Use `TODO` for code that works, but needs to be improved

# Adding features
1. Make sure there is an issue on github and assign it to yourself
1. Create a new branch the feature, based on latest `master`. Name it `00-some-keywords` where `00` is the issue ID. Example: `23-auto-update`
1. Always include the issue ID in a commit comment, e. g. `#23 implemented update task`

## Definition of done (DOD)
To be considered as "done", a feature must:
* Have >80% test coverage (line & branch)
* Be reviewed by another contributor
* Be ready to be merged into `master`