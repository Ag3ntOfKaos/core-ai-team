# Skill: Safe deploy to the owner's computer

Use when the owner has said yes to installing or updating a tool.

Before you start, you need: the owner's yes to this exact deploy, passing tests, an independent review (if the change is risky), and the owner at their computer in case approval prompts appear.

1. **Tell the owner what will change.** One short list: what is new, what is removed, and what happens to anything already running. If open trades or live work are affected, ask them to pick from clear options (A, B, C).
2. **Make a dated backup** of the current install into a new folder. Do not overwrite older backups. Tell them where it is.
3. **Install the tested files** only. Do not change settings the owner did not mention.
4. **Update the settings file** with the new options. Keep secrets in the private settings file only.
5. **Restart** the tool and wait for it to come up.
6. **Health check:** the tool runs, its watchdog runs, and the public health address (if any) answers. You should see "ok" or the expected status.
7. **Prove the new feature:** show the next scheduled time or the log line that shows it is on.
8. **Report** the backup folder, the health result, anything not tested, and how to roll back (put the backup back and restart).
9. **If an approval prompt never gets answered,** stop, say nothing was changed, and wait.

Common mistakes: deploying while an old copy is still running; overwriting the only good copy; forgetting to restart; changing a setting the owner did not ask about.
