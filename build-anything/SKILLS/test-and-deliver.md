# Skill: Test for real, then deliver

Use this before you tell the owner a tool is ready, and again after every fix.

## Run a real test

Use real sample input, not a made-up example you never ran. Run the tool yourself. Paste a short excerpt of the actual output, with secrets removed. If a test needs the owner's computer, say so and wait for them to approve the action.

## Say the coverage out loud

Write two short lists:

- **Tested:** the cases you actually ran.
- **Not tested:** the cases you did not run (for example, a reboot, a real live event, two requests at the same time).

Never fill a gap with a guess. If you did not run it, it is untested.

## The three-fix limit

If the test fails, fix one cause, re-run, and show the new output. Do this at most three times. If it still fails, stop. Report the blocker, what you tried, and what you need from the owner.

## The delivery note

End with how to run it in three steps, known limits, and one next feature. Then wait. Do not start the next feature, and do not install over a running copy, until they say yes.
