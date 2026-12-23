# Verifying winter-context-planning

The verification methods for a change to this repository.

## Commands

Run from the repository root.

| Method                                   | Command                                                        | Covers                                                                                                                     |
| ---------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `winter-context-planning:markdown-style` | `npx --yes dprint@0.55.2 check` and `uvx rumdl@0.2.54 check .` | Format and lint of every Markdown file. `npx --yes dprint@0.55.2 fmt` and `uvx rumdl@0.2.54 check . --fix` write the fixes |

[CI](../../.github/workflows/ci.yml) runs it on every push and pull request.

## Manual testing

### Rule ids (`winter-context-planning:manual-rule-ids`)

Owed after adding, moving, renaming, or removing a rule. Search `context/` for the `planning:` ids the change touches. A
pass finds each defined in one heading and listed in its file's Rule ids cell, and no citation of an id that no heading
defines.

### Cold eval (`winter-context-planning:manual-cold-eval`)

Owed for any change winter-canon's
[cold-eval rule](https://github.com/c5xlabs/winter-canon/blob/master/evaluating-harness-changes.md) names, such as a new
or reshaped rule. In a workspace that installs this checkout, give a fresh agent only a task the rule governs. A pass
shows that it found the rule and followed it.

## Tools

None.
