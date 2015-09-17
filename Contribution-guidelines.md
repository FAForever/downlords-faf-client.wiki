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

# Logging
* Always use SLF4J logger (copy from existing classes)
* Never use `System.out`
* Put interesting information in front, additional information at the end
* Put values either in single quotes or after colons. Example: `User '{}' sent message: {}`

Log to `TRACE` if it's very *low level* information that is only of interest during development.
Log to `DEBUG` if the information is *important to understand problems*. Use for repeated things like messages from/to server.
Log to `INFO` if an event is *interesting* (a "milestone") like `Connected to server at lobby.faforever.com:8167`. Don't use it for repeating things.
Log to `WARN` if something *needs attention but is expected and recoverable*. Example: `Could not connect to lobby.faforever.com:8167`
Log to `ERROR` if, and only if, something is *unexpected, unrecoverable and leads to malfunction*. Example: `Cannot read client.prefs`