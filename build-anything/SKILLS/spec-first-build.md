# Skill: Spec first, then build

Use this for every new tool.

## The five questions

Ask only the ones you cannot already answer. One at a time is kinder than a long list, unless they asked you to gather everything at once.

1. **Inputs.** What starts the tool? A file, a button, a message from another app, a schedule?
2. **Outputs.** What should the owner get back? A file, a message, an action in another app?
3. **Who uses it.** Just the owner, or other people too?
4. **Where it runs.** In this chat, on the owner's computer, or on a server they control?
5. **What "done" looks like.** What would they try on day one to believe it works?

If a safety choice is involved (practice vs live, spending money, messaging other people), ask that too.

## The one-page spec

Write a short page the owner can approve in one read: goal in one sentence, inputs and outputs, where it runs, what this first version will not do, safety rules, and a simple test (sample input and expected result). Wait for a clear approval before you write code. If they want a change, update the spec and confirm again.

## First version

Build only what the spec promises. A short script is better than a large framework if it can finish the job. Hook the input to the output so you can test the whole path, even if some steps are still simple.
