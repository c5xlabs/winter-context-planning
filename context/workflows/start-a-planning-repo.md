# Start a planning repo

Set up a requirements repo, which the framework's README calls a planning repo, and give it its first epic. Do the first
step for the tiers the repo will hold, and only the second or the third, depending on whether it holds product content.

1. **Write the README.** Add its intro and the sections [`../shared/repository-entry.md`](../shared/repository-entry.md)
   requires for those tiers.
2. **With product content**, add the root files `planning:product-areas` requires: `charter/`, `milestones.md`, and
   `delivered.md`. [`../product/index.md`](../product/index.md) routes to how each is written. Then add a folder under
   `work/` for each epic, with its `epic.md`, in the change that names the epic, following the lifecycle in
   [`../contributing.md`](../contributing.md).
3. **With engineering content alone**, create one folder per epic under `work/`, with an `epic.md` for an epic planned
   in a tracker ([`../shared/layout.md`](../shared/layout.md)).
4. **Fill it in.** Write requirements, assumptions, specs, and slices by the rules [`../index.md`](../index.md) routes
   to.
