---
title: A subagent can't ask you anything
date: 2027-01-04
summary: I told a Roundhouse subagent to ask when it was unsure, but a subagent's question comes back as its finished result.
---

[Roundhouse](https://github.com/kurenn/roundhouse) is my Claude Code plugin for Rails work. An orchestrator hands pieces of a feature to specialist agents, and one of them only writes tests. It works in two phases. In red, it writes tests that should fail because the feature doesn't exist yet. In green, it checks that they pass.

Its prompt covered the case where nobody said which phase to run. It told the agent to ask.

That's what I'd want from a person. The trouble is that a subagent has nobody to ask. It gets a task, does some work and returns a result. If it writes "Which phase should I run?", that sentence is the result. The orchestrator receives it in the same place it would receive a report about finished tests.

If things go well, the orchestrator notices, answers, and starts the agent again. I've paid for an extra round trip and nothing else is wrong.

If they don't, it reads the question as a report and moves on. Red gets skipped, so no new tests are written. A few steps later the workflow runs the suite to verify green, and the suite passes, because there's nothing new in it to fail. The feature would look test-driven without a single test behind it.

The fix was a few lines of prose. With no phase given, the agent now defaults to red. I picked red because it's the phase you can't afford to skip by accident.

While I was in there I found the same kind of mistake in other prompts. The security agent ended every report by recommending a skill that doesn't exist, and that I'd already decided never to ship. Two workflows called a first step mandatory when it lives in a separate plugin you may not have installed. Now they restate the task and carry on.

All of these read fine on the page. The instructions make sense to a person. They just asked for things the agent reading them had no way to do, and no test or linter was going to point that out.

If you write subagents, search your prompts for the word "ask". Wherever you find it, write down what the agent should do when nobody answers.
