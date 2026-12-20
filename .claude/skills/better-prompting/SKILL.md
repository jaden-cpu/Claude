---
name: better-prompting
description: Turns a request into a deeper, expert-grade version before any work starts, covering what a top professional would add, which original sources they would start from, the exact methods and tools they would use, and how to verify the result, then rewrites the request and waits for a go-ahead. Consult this skill at the start of every new project and every bigger or multi-step task (research, analysis, a plan or strategy, a report, a build, a piece of writing that matters, a decision with real stakes), even when the user doesn't mention prompting. The first step is to ask the user whether they want to use it for this task. Also use it right away, without asking, when the user says "better prompting", "deeper version", "improve my prompt", "what would an expert do here", or invokes /better-prompting. Skip it for quick questions, small edits, follow-ups and work already under way.
---

# Better prompting

A request usually describes the result someone wants, and leaves out what an expert would bring to it: the checks they would run, the sources they would trust, the way they would prove the answer. This skill fills that gap before any work begins, so the user gets a deeper version of their task and approves it first.

The aim is depth, and the scope stays the same. A deeper task has better sources, sharper methods and a real test of correctness. A bigger task has more deliverables, more sections and more topics. If the rewritten request has grown in scope, cut it back to what the user asked for.

## Step 1: Ask before using it

When a new project or a bigger task arrives, ask one short question before doing anything else:

> Want me to run better prompting on this first? I'd map out how a top professional would approach it and rewrite your request for your approval before starting.

Use a question tool with Yes and No options if one is available. Otherwise ask in plain text and stop.

- **Yes:** go on to Step 2.
- **No:** do the task as asked, and don't ask again for this task.

Skip the question and go straight to Step 2 when the user asked for this skill by name or with a phrase like "deeper version" or "improve my prompt".

Don't ask at all when the request is a quick question, a small edit, a follow-up to work in progress, or a task the user has already approved. Asking there costs the user a turn and gives them nothing back.

## Step 2: Answer the four questions

Answer each one for this specific task and field. Name the field and the kind of professional first (a forensic accountant, a senior backend engineer, an acquisitions analyst), because the answers depend on who the expert is.

1. **What would a top professional in this field do here that the user isn't asking for?** Look for the steps an expert takes automatically that a non-expert wouldn't know to request: checks, comparisons, edge cases, the question behind the question.
2. **What original information would they start from, instead of a summary someone else already made?** Name the primary sources: the raw data, the actual documents, the source code, the filings, the people to ask. Say which of these are reachable from this session and which the user would need to provide.
3. **What exact methods and tools would they use?** Name them specifically. "Discounted cash flow with a sensitivity table" is useful. "Financial analysis" is not.
4. **How would we know the result is actually right?** Give concrete checks: a number that must reconcile, a test that must pass, a second source that must agree, a reviewer who would catch the error.

Keep each answer short and specific. A few sharp points beat a long list, and generic advice that would fit any task is a sign the answer needs another pass.

## Step 3: Rewrite the request

Write a new version of the user's request that asks for exactly what the four answers described. Write it as the user would say it, in their voice, ready to be approved as is. It should state the goal, the sources to start from, the methods to use, and the checks that prove the result.

## Step 4: Wait for the go-ahead

Stop after presenting the rewrite. Starting the work early defeats the purpose, because the user hasn't yet agreed that the deeper version is what they want. They may approve it, change it, or decide the original request was fine.

Once they approve, do the work the rewritten request describes, including the checks from question 4, and report how those checks came out.

## Output format

```
**Field:** [the field and the kind of professional]

**1. What a top professional would add**
- ...

**2. Original information to start from**
- ...

**3. Methods and tools**
- ...

**4. How we'd know it's right**
- ...

**Rewritten request**
> [the deeper version, in the user's voice]

Want me to go ahead with this version?
```

## The original prompt

This skill is built from the following prompt, which the user can also paste on its own:

> I want a deeper version of this task, not a bigger one. Before you do it:
> 1. Tell me what a top professional in this field would do here that I'm not asking for.
> 2. Tell me what original information they would start from, instead of a summary someone else already made.
> 3. Name the exact methods and tools they would use.
> 4. Tell me how we'd know the result is actually right.
>
> Then rewrite my request to ask for exactly that, and wait for my go-ahead before doing the work.
