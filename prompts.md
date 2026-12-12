# Prompts

Short prompts to use in a chat inside your Spotify Cleanup Project.
The Project instructions do the heavy lifting; these just start or steer a session.

## Start

| When | Prompt |
|---|---|
| First time | `Start Phase 0` |
| Every cleanup after that | `Spotify cleanup run. Follow the Project rules.` |
| After a long break | `Spotify cleanup run. Show me the "Since last cleanup" summary and wait.` |

## Steer the work

| Goal | Prompt |
|---|---|
| Get going fast | `Show me the 3 changes with the highest impact and lowest risk – just those, first.` |
| Test a structure | `Stress-test this structure: where will it break down in 6 months?` |
| Test against real use | `Which of these folders would I actually have opened in the last 3 months?` |
| Speed up Inbox triage | `Explain each proposal in max 5 words.` |
| Better questions | `Before Phase 1, ask me 3 questions about how I listen that would change the structure most.` |
| Check before acting | `Before you execute, list what you'll click, in order.` |

## Approve changes

Reply to a Change Plan with item numbers:

```
Approve 1–5, 8. Skip 6. Change 7 to "🏃 Running – fast".
```

Nothing is deleted unless you write `delete` explicitly, and never in the same round as
archiving.

## Undo

```
Undo item 4 from the last run.
```
