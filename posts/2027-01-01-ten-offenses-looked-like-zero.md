---
title: Ten offenses looked like zero
date: 2027-01-01
summary: A lint hook in Roundhouse searched RuboCop's output for "0 offenses", which also matches "10 offenses detected".
---

[Roundhouse](https://github.com/kurenn/roundhouse) is my Claude Code plugin for Rails work. One of its hooks runs RuboCop on each Ruby file Claude edits and is supposed to pass any complaints back. I was already in that script because its output wasn't reaching Claude at all. The output had problems of its own.

To decide whether a file was clean, the hook looked for the text `0 offenses` in RuboCop's output. Read that next to this line:

```
10 offenses detected
```

It's in there. A file with exactly 10, 20 or 30 offenses was reported as clean. Nine would be flagged and ten would pass.

The silly part is that RuboCop had already answered the question. It exits 0 when the file is clean, 1 when it finds offenses, and 2 when it couldn't run properly. My script had `|| true` on that command, which threw the exit code away, and then tried to work out the same answer by reading English.

Now the hook uses the code. On 1 it reports the offenses. On 0 it stays quiet. On 2 or higher it also stays quiet, because RuboCop never ran. The old version would have handed Claude a Bundler error as if it were a list of style problems.

There was a second bug in the same script. Before running anything, the hook checks that the project uses RuboCop:

```
grep -q "^\s*rubocop"
```

`\s` isn't part of POSIX, and the grep that ships with macOS isn't guaranteed to read it as whitespace. RuboCop is always indented in a `Gemfile.lock`, so if the pattern doesn't match, the hook decides there's nothing to do. On a Mac, it could skip linting forever and never print an error. A plain space in the pattern fixed it.

Both bugs failed in the same direction. When the script got confused, it acted as if everything was fine. A broken check that looks like a passing one can sit there for a long time. The hook still says nothing when RuboCop can't run, but now that's a choice I made on purpose.

If you have shell scripts guarding anything, search them for `|| true`. Some will be there for a good reason. Mine was hiding the only answer I needed.
