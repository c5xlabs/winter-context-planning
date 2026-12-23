# ❄️ winter-context-planning

winter-context-planning is a planning framework for software that agents build. It is a set of rules for a planning
repository, installed as a [Winter](https://github.com/c5xlabs/winter) extension, that keeps every step from idea to
delivered work written down where people can read it and agents can act on it: what the product promises, what
engineering commits to, and the small changes that get it built.

## ✨ Features

- **Product intent with a home**: a charter, the people you serve and what they are trying to do, milestones, and one
  folder for each epic, grouped into initiatives or split across several products as the work grows
- **Requirements in two tiers**: product says what a user can count on, engineering says what it commits to beyond that,
  and a requirement that serves a product promise names it
- **Nothing assumed silently**: where product intent is missing, engineering writes down what it assumed until product
  confirms or rejects it
- **Decisions that stay findable**: each one is recorded beside the work it affects, open until the call is made
- **Slices agents can build**: an epic is cut into small, ordered changes that leave the main branch releasable after
  each one
- **Stable names**: people, requirements, and decisions have ids that documents, trackers, and commits can cite
- **Mockups, diagrams, and sequences**: optional pictures and stories beside the epic they explain
- **Workflows and review**: guides for slicing an epic, publishing it as issues, and archiving it once delivered, and
  rubrics for reviewing requirements, specs, and slices

## 🚀 Installation

Add to the workspace's `.winter/config.toml`:

```toml
[[standalone_repository]]
name = "winter-context-planning"
url = "git@github.com:c5xlabs/winter-context-planning.git"
path = ".winter/ext/winter-context-planning"
```

Then run `winter workspace setup`.

## 🏔️ Quick start

From a workspace that has the framework installed, ask your agent:

> Set up a planning repo for my product with the Planning Framework, and write its first epic with me.

A planning repo, or requirements repo in the rules, can hold product content, engineering content, or both.
[Start a planning repo](./context/workflows/start-a-planning-repo.md) has the steps, and
[the lifecycle](./context/contributing.md) follows an epic from its first sentence to delivered.

## 🧩 How it works

A planning repo describes change: what is about to be different in the software, and why. What the software already does
stays documented with the software. Once an epic ships, its folder is frozen as the record of what was promised and how
it was to be built.

Product intent can live in the same repo, in another one, or in a tracker or wiki; the planning repo's README says where
each kind of id resolves. The rules stay in this extension, and your repo reads correctly without them. Agents load them
when a task needs them, through the [rule index](./context/index.md). The framework is rules only: it adds no skills,
agents, or tooling.

## Contributing

winter-context-planning is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
