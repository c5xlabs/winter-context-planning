# Slice an epic

Cut an epic into the ordered changes that build it, writing its `slices/` folder, either for the first time or after its
requirements or spec change. [`../engineering/slices.md`](../engineering/slices.md) says what a slice holds and how
slices are cut; this is the order of work.

1. **Read the sources.** In the epic folder: `epic.md`, the product requirements, or the upstream intent the repo
   README's Upstream schemes table points to, `engineering.md`, `assumptions.md`, the spec, and `decisions.md`. Then the
   `engineering.md` of its initiative, project, and root, the shared contracts its spec links to, and the `epic.md` of
   every epic it builds on. Then what each target project declares about how its changes are verified.
2. **Choose the strategy** for how the change reaches a system already in use. If the epic's constraints don't settle it
   and the choice matters, record a decision first.
3. **Cut and order the slices** (`planning:slice-cuts`, `planning:slice-order`): seam first, then each entrypoint,
   migration, proof, and harness, within the strategy's sequence. Number them in build order.
4. **Fill the gaps.** A fact a slice needs that no source states goes to its home first, as an assumption, requirement,
   decision, spec section, or open question, so the slice can cite it.
5. **Write the files** (`planning:slice-files`), pointing `code:` at the code each slice changes and each acceptance
   check at the method that verifies it. When re-slicing, a filed slice that still describes the same change keeps its
   name and `external:` (`planning:slice-lifecycle`).
6. **Update the sequence.** If the epic has a `sequence.md`, rewrite it to match the new slices (`planning:sequence`).
   An epic without one doesn't need one.
7. **Check the cut** against [`../review/slices.md`](../review/slices.md).
8. **Record readiness.** For an unstarted epic, set `ready` only when the preparation meets `planning:epic-status`;
   otherwise keep it `planned`. Update affected milestone rows under `planning:milestone-registry` in the same change.
   Re-slicing work already in progress does not reset its status.
9. **Report** the slices in order with their dependencies and every gap filled or left open, then commit
   (`planning:commit-messages`).
