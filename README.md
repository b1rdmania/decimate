# Decimate

A Claude Code skill that clears dead findings out of a messy project's notes, so agents stop acting on them.

## Install

```bash
git clone https://github.com/b1rdmania/decimate ~/.claude/skills/decimate
```

## Usage

Open Claude Code in the project and say one of these:

```
decimate this project
the notes contradict each other
you're quoting old findings
what's actually true on this project
```

## What it does

```mermaid
flowchart TD
    A[Agent memory, repo docs, handovers, issues] -- claims that steer work --> B[Label each claim]
    B -- checked against code, data and dates --> C[Report: dead claims, questions, plan]
    C --> D{You say yes?}
    D -- no --> E[Nothing changes]
    D -- yes --> F[Write one front page]
    F --> G[Archive old versions, correct dead claims in live files]
    G --> H[Search again and count what is left]
```

- Labels each claim true, not decided, out of date, not measured since, or unknown
- Looks for changes made after each result, so an old test score is not read as the current one
- Treats merged, deployed and measured as three different states
- Asks up to five questions that only you can answer
- Writes one front page, under 8 KB, that wins when notes disagree
- Searches the live files for each dead claim and corrects it where it stands

## Example

| Claim in the notes | What the check finds | Label |
|---|---|---|
| "Search finds 20% of matches" | One test in March. The search was rewritten in April. | Not measured since |
| "The nightly job is on" | The job was removed from the config. | Out of date |
| "We are moving to Postgres" | An agent suggested it. Nobody agreed to it. | Not decided |

## What it doesn't do

- Does not change a file before you approve the plan
- Does not delete files. Old versions go to a dated archive folder
- Does not merge. Repo changes go on a branch
- Does not clean a whole memory folder. It works on one project at a time
- Does not shorten a single document or tidy code

## Requirements

- `gh`, authenticated, to read issues and pull requests (optional)

## License

MIT
