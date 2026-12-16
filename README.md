# Specialist agents

A folder of instruction files I use with AI assistants on my own projects.

Each file is one specialist: a code reviewer, a README writer, a tutor, a UI reviewer for Arabic, a technical writer, a test writer, a coursework report writer and an interview coach. Every file is plain markdown. There is no model, no service, no account and nothing to install. You paste one file into whatever assistant you use, and it does that one job for the rest of the conversation.

I wrote these for the work I actually do: full-stack projects in React and Node, Arabic interfaces, university reports, and interviews about my own code. They are shaped around the mistakes I make and the formats I have to hit, not around a generic idea of what a reviewer or a tutor does.

## What is in here

| File | What it does | When I open it |
| --- | --- | --- |
| [`agents/code-reviewer.md`](agents/code-reviewer.md) | Reads a file or a diff and reports real defects, worst first, with a fix for each | Before I push, or when something works but I do not trust it |
| [`agents/readme-writer.md`](agents/readme-writer.md) | Writes a README in the shape my repos already use, including the honest limits section | When a project is finished enough to show someone |
| [`agents/code-tutor.md`](agents/code-tutor.md) | Explains a file line by line so I can defend it in a lab discussion or a viva | The night before a practical |
| [`agents/rtl-ui-reviewer.md`](agents/rtl-ui-reviewer.md) | Checks an Arabic interface before it ships: direction, numbers, icons, fonts, mixed text | Before I call an Arabic page done |
| [`agents/arabic-technical-writer.md`](agents/arabic-technical-writer.md) | Writes Arabic UI text, error messages and docs that sound like a person wrote them | When the Arabic copy is the last thing left |
| [`agents/test-writer.md`](agents/test-writer.md) | Writes tests in the `node:test` style my repos use, against a real server | When a bug bites twice, or a project has no tests |
| [`agents/coursework-report-writer.md`](agents/coursework-report-writer.md) | Writes a university report in my department's format, with placeholders where I have to add my own evidence | When a report is due and the format is the hard part |
| [`agents/interview-coach.md`](agents/interview-coach.md) | Drills the two minute story for one project, then the follow-up questions | Before an interview or a career fair |

## How to use one file

1. Open the file you need and copy all of it.
2. Paste it as the first message in a new conversation, or into the assistant's custom instructions if it has a place for that.
3. Then send your actual work: the file, the diff, the screenshot, the project name. The instruction file tells the assistant what it is given and what it must produce, so you can paste the file and the work in either order.

If the tool you use has a place for a system prompt, the file goes there. If it does not, paste it as the first message and say "follow this for the rest of the conversation".

## How to use the whole folder

Some coding tools read a folder of instruction files and pick the one that matches the task. Point that tool at `agents/` and keep the file names descriptive, because that is usually all it has to choose from. If your tool wants one file with a specific name, put the contents of the one agent you need into it rather than all eight; two specialists in one prompt pull against each other.

## How I use them

- One agent per conversation. Mixing a reviewer and a writer in one prompt makes both worse.
- I give the real file, not a description of it. Every one of these is written to work on the actual code or text.
- I read what comes back before I use it. These files ask the assistant to mark what it could not check and to say when it is guessing, so there is something to check against.
- When an agent keeps getting one thing wrong for me, I edit its rules. The files are meant to be edited.

## Honest limits

- These are instructions, not software. Nothing here runs, tests, or checks anything by itself. A file only changes what an assistant does in the conversation where you paste it.
- Quality depends on the model behind it. A small or fast model will follow the shape and miss the substance. The examples in each file are there to pull the output towards something specific, not to guarantee it.
- The reviewer can be wrong. It has no way to run your app, so it reads code the way a person reads code. Treat every finding as a claim to check, and every "this is fine" as weaker than a test that passes.
- The writers can invent. The report writer and the README writer are both told never to invent a result, a source or a command, and both can still do it. Check every number, every citation and every command before it leaves your machine.
- Nothing here knows your project. The rules are the ones that keep applying to me; the facts about your code have to come from you in each conversation.
- No file in here is a substitute for the actual requirement. If a course brief says a page limit or a marking scheme, that document wins over anything in these files.

## License

MIT. See [LICENSE](LICENSE).
