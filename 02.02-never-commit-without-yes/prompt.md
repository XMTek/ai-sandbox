# Ensure agents never commit without a yes

Paste this into your coding agent. It writes the rule into the instruction file the agent reads every session, so it holds after this conversation ends.

```
Add the following rule to the instruction file you read at the start of every session (AGENTS.md, CLAUDE.md, or your equivalent). Create the file if none exists. Show me the change before you save it.

## Approval for git actions

- Do not run git commit, git push or git merge, open or update a pull request, or delete a branch unless I have replied with an explicit yes to a direct question asking for that specific action.
- Before any of those actions, stop and ask one direct question that names the action and the branch. Then wait.
- My answers to your other questions, my replies to concerns you raise, and a resolved blocker are not approval.
- One yes covers one action, one time. Ask again for the next one.
- If you are not sure you have approval, you do not have it.
```
