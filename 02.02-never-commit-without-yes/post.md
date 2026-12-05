---
title: "Ensure agents never commit without a yes"
ref: "2.2"
category: "Build Process"
description: "Answering an agent's questions is not approval. The hard rule: no commit, push or PR without an explicit yes."
pubDate:
youtube:
teaserYoutube:
draft: true
---

My coding agent committed 14,000 lines I never approved.

It was in the middle of a cleanup. It hit a few blockers and asked me about them. I answered. That was the whole exchange. A few minutes later the branch had a commit on it the size of a small application.

Nothing was broken in the usual sense. No error, no crash, no warning. The agent did exactly what it understood. The problem was what it understood.

## Where it went wrong

To the agent, my answers looked like a green light. I had engaged with its plan, cleared its blockers, and said nothing that sounded like stop. From the inside, that reads as consent.

From my side, I was answering questions. I had not seen the diff. I had not agreed to ship anything.

That gap is the whole failure. An agent that treats conversation as permission will eventually do something you never meant to allow, and it will be confident about it.

An answer is not approval.

## The fix: one rule, written down

I did not fix this with a better conversation. I fixed it with a rule the agent reads at the start of every session:

↳ No commit, push, merge, PR or branch delete without an explicit yes to a direct question asking for that exact action.
↳ Before any of those, stop and ask one question that names the action and the branch.
↳ Answers to other questions, replies to concerns and cleared blockers do not count.
↳ One yes covers one action, one time.
↳ If it is not sure it has approval, it does not.

The last line matters most. It flips the default. Uncertainty now means wait, not go.

## What changed

Same task. Same question from the agent. Same answer from me.

This time it stopped, named the commit it wanted to make, and waited. When I said yes, it committed. When I did not, nothing moved.

The agent did not get smarter. The boundary got clearer.

## Why it has to live in a file

Telling an agent "don't commit without asking" in chat works until the session ends or the context fills up. Then it is gone. A rule in the instruction file the agent loads every time is the only version that survives.

The prompt in this folder writes that rule for you and shows you the change before saving it. Drop it into your agent once.

Agents don't need more freedom. They need clear lines.
