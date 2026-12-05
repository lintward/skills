# Teardown No. 1: grill-me, by Matt Pocock

*Lintward's first teardown. One real public skill, taken apart line by line: what it gets right, where it creaks. Skill text checked against the live repo on 2 December 2026.*

**The skill:** `grill-me`, from [mattpocock/skills](https://github.com/mattpocock/skills), one of the most-followed public skill collections going. Its job: interview you about a plan or design until every decision has been forced into the open, then write down what was decided.

**The surprise:** the skill you install is barely there. The whole of `grill-me/SKILL.md` is seven lines and 157 bytes. The frontmatter switches off model invocation, and the body is a single instruction: call the Skill tool with "grilling". All of the actual behaviour lives in a second, model-invoked skill called `grilling` (30 lines, about 2 KB). So this teardown is really of the pair.

## What it gets right

**The split is the design.** The user-invoked half is a stub that a person triggers deliberately; the model-invoked half carries the discoverable description, including when to use it ("uses any 'grill' trigger phrases"). One engine, several doors: `grill-with-docs` drives the same `grilling` skill, so the interview behaviour exists in exactly one place and cannot drift between copies. Most skill authors duplicate the prompt into every entry point and then maintain all of them badly.

**It only asks questions that can be answered.** The skill maps your plan as a "design tree" and works the "frontier": the decisions whose prerequisites are already settled. A question that depends on an answer you have not given yet belongs to a later round, full stop. This one rule kills the most annoying failure mode of interview-style skills, where the agent asks about step nine while step three is still open.

**Every question arrives with a recommendation.** The format is fixed: numbered question, then the agent's recommended answer, and each question is worded so that "yes" accepts the recommendation. The user can run a whole round on yeses and save their energy for the two answers they actually disagree with. Defaults with consent, instead of a blank form.

**Facts are not the user's job.** When a question needs something from the environment, the skill sends a sub-agent with a fresh context to go and find it, and it does not block the interview while it waits: ask anyway, flag it as pending, move on. Two failure modes designed out in one paragraph: interrogating the user for things the agent could look up, and stalling the session on a lookup.

**It knows when it is finished.** The session ends when the frontier is empty, not when the agent gets bored. If the user tries to wrap up early, the skill checks whether they really want to stop. And it closes by writing the decisions and their status to a `DECISIONS.md` file, so the outcome is an artefact you can hand to the next session, not chat history you have to scroll for.

## Where it creaks

**The ending can fail on its own permissions.** `grilling` declares an `allowed-tools` list of Task, Glob, Grep and Read, the tools it needs to fetch facts. But its final step is writing `DECISIONS.md`, and neither Write nor Edit appears in that list. On a setup that enforces the list strictly, the skill can run a perfect interview and then be unable to save the result. The fix is one line; that it survived this long suggests nobody linted the ending against the frontmatter.

**`DECISIONS.md` has no overwrite discipline.** It is written to "the current working directory", wherever that happens to be, and the skill says nothing about an existing file of the same name. Run two grilling sessions in one project and the second summary can quietly replace the first. No append rule, no date in the filename, no merge instruction.

**No budget on a round.** "Ask the whole frontier in one round" is clean logic and rough ergonomics. On a large design tree the frontier can run to fifteen or twenty questions at once, and the skill offers no chunking, ordering or priority guidance. Relentless is the brand, but the user still has to survive the round.

**The tree only grows one way.** Settled decisions push the frontier outward, but there is no rule for the common moment when a later answer undermines an earlier one. No pruning, no revisiting, no "this reopens Q3". Real plans loop back; this interview only moves forward, and it relies on the agent improvising when reality loops.

**The stub is a single point of failure.** Copy `grill-me` on its own, without its sibling, and the entire skill is a call to a skill that is not there. Nothing in the stub checks, degrades or explains. The pair-install is documented in the repo's setup, but the file itself travels badly, and skill files travel a lot.

## Verdict

This is one of the best-built public skills we have taken apart, and it earns it the boring way: a clear model of the work (a tree, a frontier, rounds), a strict format, a defined ending, and almost no wasted words. Its faults are not in the interview; they are at the edges, in the permissions for its own final step and in what happens on the second run. Steal the structure freely. Lint your endings.

*Next teardown in two weeks. The free Lintward pack lives at lintward.dev.*
