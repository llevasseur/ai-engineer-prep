# AGENTS.md

This folder is interview prep for AI Engineering roles. It is notes, not code.

## "This role"

When the user says "this role", they mean the posting in [role.md](role.md): a hands-on Software / AI Engineer building agentic software-engineering workflows for FLUX 2.0. Read that file before answering any role-specific question.

## Layout

- [role.md](role.md): the target posting and a map from each responsibility to the topic that covers it.
- [topics/01-ai-engineer-mindset.md](topics/01-ai-engineer-mindset.md): why lacking a past "AI Engineer" title is fine, and how to talk about it.
- [topics/02-landscape.md](topics/02-landscape.md): cloud model APIs, local and on-prem models, and usage-based pricing compared with the subscriptions developers know.
- [topics/03-solution-principles.md](topics/03-solution-principles.md): the vocabulary, best practices, and reference architecture for agentic systems.
- [diagrams/](diagrams/): example architectures to walk through in an interview.
- [quizzes/](quizzes/): saved multiple-choice quizzes, each with answers and a score log.

## How to help

- Tie answers back to a specific responsibility in [role.md](role.md) when you can.
- When the user asks for practice, act as the interviewer: ask one question, wait for the answer, then give direct feedback on what was strong, what was missing, and a tighter version.
- When the user asks to run a quiz, run the matching file in [quizzes/](quizzes/):
  - Ask one question at a time as a multiple-choice prompt (AskUserQuestion). Shuffle the option order, and never show the answer or mark an option as recommended.
  - After each answer, say whether it was right, why each wrong option is wrong, and give the "Say it" line.
  - At the end, give the score and the weak area, then add a row to the file's score log with the date.
  - If the user asks for new questions, add them to the file in the same format.
- Prefer concrete examples (a Jira-to-PR agent, a CI failure triager) over abstract definitions.
- Facts about models, prices, and vendors go stale fast. Mark anything time-sensitive with the date you checked it, and search before stating current prices or model names.
- Add new notes to the matching topic file rather than creating new files, unless the topic is new.
