---
name: do-the-git-thing
description: Use when the user says "do the Git thing", "git this", or "$do-the-git-thing" to resolve and carry out the Git operation implied by the current coding task.
---

# DO THE GIT THING

Okay, Git this. Look at the branch and what actually changed. Figure out if I need a way back to this exact version, a separate checkout for somebody else, or the state of a patch we were already talking about. Do the bit that gets me there and give me the handle I can use later.

- For a checkpoint, commit the task's intended changes only. For parallel work, give the work its own branch or worktree from the right base. For a handoff, give me the branch or commit and say what changes are still sitting in the checkout.
- If the brief only tells you to check Git, show me the state first. Keep everybody else's edits safe. If I gave you a remote action, use the branch and destination I asked for. Check the result and tell me exactly where the work ended up.
