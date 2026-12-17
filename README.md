# Blueprint: project-docs

A small `docs/` folder that lets anyone, person or agent, **pick up the project without the chat
history**. Each file answers one question, so nothing is written twice.

| File | Answers | Changes |
|---|---|---|
| `00-vision.md` | What is this, for whom, and what is it not? | Rarely |
| `01-decisions.md` | What did we agree, and when? | After every decision |
| `02-proposals.md` | What was suggested and still needs a yes or no? | Often |
| `03-questions.md` | What do we still need to ask? | Often |
| `04-status.md` | **Where are we and what comes next?** | Every session |
| `05-structures.md` | Where does each folder and file live? | When the structure changes |
| `06-roadmap.md` | What will be built, in what order? | When the plan changes |
| `07-experiments.md` | What did we test and what did we learn? | After each test |
| `diagrams/` | The same, drawn (`#project-diagrams` can create them) | When the design changes |

> **You are the agent.** The content comes from the project and from the person, never from this
> Blueprint. Write in the person's language, and translate the file names if the project does.

## Start here

| The request is… | Read, in this order |
|---|---|
| Create the documentation | `architecture/overview.md` → `templates/` → `skills/start-docs/` |
| Organize docs that already exist | `architecture/overview.md` → `skills/start-docs/` (step 2) |
| End of a work session | `skills/record-session/` |
| See how a good entry looks | `examples/freshcart.md` |

Check the result against `architecture/anti-patterns.md`.

## Rules

1. **A decision is what the person confirmed.** An idea from the agent is a proposal until then.
2. **Each fact lives in one file.** The others link to it.
3. **Every decision has a date** (`YYYY-MM-DD`). A replaced one is crossed out, not deleted.
4. **`04-status.md` is the handover.** Someone with no history must be able to continue from it.
5. **Only what was verified is "done".** Say what is missing just as clearly.
6. **No secrets:** no passwords, tokens or customer data. Say where the secret is kept instead.
7. **Start small.** Create only the files the project needs today; `04-status.md` is always one.
