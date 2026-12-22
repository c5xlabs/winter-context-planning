# Specs

A `spec.md` holds technical contracts: how an epic's requirements get built, or what several epics build together.

## Spec contracts (planning:spec-contracts)

Give an epic a `spec.md` when its implementation mechanics serve different readers from its requirements, and split it
into a `spec/` folder of leaves once it grows (`planning:file-or-folder`). Give an initiative or a project one, in the
same form, only to hold a contract its epics share (`planning:shared-contracts`). The reader is a senior engineer who
thinks in contracts, interfaces, domain models, and payloads, so a spec is mostly artifacts.

`spec.md` uses these `##` sections, in this order, each optional:

1. `System` — what talks to what, as a diagram, component list, service table, or code; the external services the work
   depends on, with the limits and timeouts the design relies on.
2. `Domain` — types and interfaces in the system's language, plus a state diagram where state matters.
3. `Interfaces` — endpoints with method, path, and request, response, and error payloads with status codes; events by
   name and payload type; internal abstractions by signature.
4. `Flows` — sequence diagrams for behaviour that crosses services, including failure and retry paths.
5. `Data` — schema as DDL or tables, plus migrations.
6. `Open questions` (`planning:inline-questions`).

A `spec/` leaf is named by whatever reads best — use case, contract, or area — uses any of these sections or others it
needs, and has no index.

In either form, artifacts come first. A sentence says only what no artifact can, such as idempotency, ordering, or
failure behaviour, ideally as a comment inside the artifact and in the engineering voice (`planning:engineering-voice`).
Mention an `engineering:` or `product:` id where a piece serves it, often in a code comment, but never list what the
spec satisfies or restate a requirement, or behaviour a cited source already defines. The requirement carries the prose,
the behaviour and its reason; the spec shows only the contract or flow that delivers it. A requirement, then the spec
fragment answering it:

```markdown
## Reserve once (engineering:reserve-once)

A retried reservation request never creates a second reservation for the same pickup window, whether the client or a
worker retries it.

Acceptance:

- Replaying a reservation request returns the first reservation and creates no second one.
```

```ts
// engineering:reserve-once
// POST /tools/{toolId}/reservations, Idempotency-Key: <uuid>
async function reserve(toolId: string, windowId: string, key: string): Promise<Reservation> {
  const claimed = await requests.insertPending({ key, toolId, windowId }); // unique on key: a replay loses the insert
  if (!claimed) {
    const prior = await requests.findByKey(key);
    return prior.status === "pending" ? retryLater() : prior.reservation; // 409 while the winner is still reserving
  }
  const reservation = await reservations.create(toolId, windowId); // only the winner creates the reservation
  await requests.complete(key, reservation);
  return reservation;
}
```

Some things look at home in a spec but belong elsewhere: rationale and options weighed go in a decision; metrics,
alerts, and logging targets are requirements; and UX definition stays with the upstream intent. A spec also has no
narrative paragraphs, landing order or task steps, verification sections, routing index, or `What already holds` or
carry-over section.

When a decision overtakes a spec, correct the spec in place, or delete a leaf that no longer applies.

## Shared contracts (planning:shared-contracts)

A contract several specs answer to lives in one place: the spec at the narrowest level that covers the epics building or
adding to it. An epic that only uses the contract doesn't count.

- **Epic** — one epic builds it, such as the capability epic others rely on (`planning:capability-epics`).
- **Initiative** — several of its epics, delivered ones included, build or add to it.
- **Project** — live epics that don't share an initiative build or add to it. A repo without projects keeps this spec at
  its root. In a repo with projects the root has no spec, and `planning:cross-project` places a contract that crosses
  projects.

An epic's spec links up to the shared parts it builds or uses, says which it builds, and never copies them. It keeps the
detail of what it adds. An initiative's or project's spec holds only what is shared, never a summary of its epics'
specs, and never relies on an epic's detail to be understood. It may list what each epic adds, with a link to each.

> `epic:reliable-borrowing/reservations` and `epic:reliable-borrowing/deposits` both add events to one member feed. The
> event envelope and the list of event names sit in the initiative's `spec.md`; each epic's spec defines the payloads of
> its own events and links to the envelope.

When a new epic means a contract belongs at a higher level, the change that adds the epic's part moves the contract up
and leaves links to it behind. A spec already frozen stays as it is, and the higher spec states the whole contract as it
now stands. There is no `contracts/` folder.

## Spec freeze (planning:spec-freeze)

A spec freezes when the epic or initiative holding it is delivered, and moves with it to `delivered/`
(`planning:delivered-archive`). An initiative's spec therefore stays live while any of its epics is. What got built is
documented in the owning project repo, not here. Later work on the same capability is a new epic with its own spec,
which cites the frozen one where it builds on it and never edits or deletes it.

A project is never delivered, so its spec never freezes. It holds a contract only while live work builds or adds to it.
Once none does and the project's own repo documents the contract, delete it here and repoint the links to it, those in
delivered specs included, at that documentation. Delete the spec when its last contract goes. The root's spec in a repo
without projects works the same way.

A frozen spec may link to one that is still changing. The link leads to the shared contract as it stands now, not as it
stood at delivery. The frozen spec records only what its own epic or initiative added, and git keeps the earlier shared
text.
