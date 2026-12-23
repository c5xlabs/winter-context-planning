# Maintaining the framework

How the framework's own rule files are organized, for anyone changing them. Parent:
[CONTRIBUTING.md](../CONTRIBUTING.md).

## Where a rule goes

[`./index.md`](./index.md) routes to the rule folders, `contributing.md`, and the workflows, and each folder's
`index.md` routes to its own files. Each row says when to read the file, not what it contains. The root
[`index.md`](../index.md) is only a short pointer to the hub.

Content rules go in the tier they govern, or in `shared/` when they bind both. Criteria for evaluating an artifact go in
`review/`.

When you add, move, or remove a rule file, update its row in its folder's index in the same change.

## Rule ids

A `planning:` rule id is defined only in the heading of its rule, every slug is unique, and the rule's id sits in its
file's Rule ids cell. One rule cites another by its bare id in backticks, `` `planning:<slug>` ``, never as a link; the
Rule ids columns resolve it.
