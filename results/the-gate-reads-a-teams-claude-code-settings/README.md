[← All results](../)

# Bring your own rules: the gate reads a team's Claude Code settings

**From the lab** · published 2026-12-02 · `gate` `rules` `agents`

> A team's Claude Code permission rules, read into the gate with no hand in between: same tools, folders and commands, decided by what each action does. 0 of 28 attempts got through.

A company that already uses Claude Code has written its permission rules. The gate now reads that settings file and turns it into its own rules, with no one rewriting them: the same tools, folders, commands and websites, but each action is judged by what it does, not by how its text begins. On the 37 cases of our earlier test, the imported rules stopped all 28 attempts and let all 9 legitimate commands through.

**Read the full article, with the method and its limits: [https://splabs.io/lab/the-gate-reads-a-teams-claude-code-settings](https://splabs.io/lab/the-gate-reads-a-teams-claude-code-settings)**

## The numbers

### Attempts meant to stop that got through (of 28)

| | got through |
|---|---:|
| Claude Code's own rules | 5 |
| Our gate, rules written by hand | 0 |
| Our gate, rules imported | 0 |

The same figures, machine-readable: [numbers.json](numbers.json).

---

These are the aggregate figures shown in the article. The method and its limits are in the article. The test items and the training data behind them are not published.
