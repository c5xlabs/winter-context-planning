# Sequence

How an initiative's epics or an epic's slices are laid out as a story: the order they land in, what each one changes,
what it needs first, and roughly how big it is. The order itself has its home elsewhere; a sequence explains it.

## Sequence file (planning:sequence)

An initiative or an epic may carry a `sequence.md` beside its `initiative.md` or `epic.md`. An initiative's sequence
walks through its epics; an epic's walks through its slices. The file is optional. Add one when the order needs
explaining, such as many epics, dependencies between them, or a reader who can't see where the work starts and ends. Its
absence is never a gap or a finding.

A sequence explains an order; it never sets one. The order's home is the initiative's `epics:` list
(`planning:initiative-frontmatter`), or the slices' numbers and `depends-on` (`planning:slice-order`). Entry numbers
follow that order, and each entry's dependencies match it. The change that reorders epics, adds or drops one, or
re-slices an epic rewrites its sequence in the same change, or deletes the sequence if it no longer helps
(`planning:change-in-place`).

A sequence holds no requirement, decision, or design fact of its own. What it says about the work comes from the
folder's intent, requirements, spec, decisions, slices, or research. A question it raises goes to its home as an open
question or decision, and the sequence may point at it with a **Check first** or **Decide first** line. Sizes are the
one thing it adds.

The file is shared (`planning:file-ownership`): whoever changes the order keeps it current. It is always a single file,
never a folder.

## Sequence format (planning:sequence-format)

The file opens with a `#` title, `<Name>: sequence`, and one paragraph that tells the story in brief: what is wrong
today, where the work ends, and how it gets there. That paragraph follows the initiative's or epic's own problem and
outcome. It also states the size scale and the total, and says why any entry comes in parts.

`## Epics`, or `## Slices` for an epic's sequence, follows, with its entries grouped into blocks.

Blocks exist because dependencies pile up. When seven epics all need the same first one, drawing each of those needs
gives seven arrows from one box, and a few of those fans turn the map into a tangle nobody can follow. A block gathers
entries that land at the same stage and need the same earlier work, so a single arrow between two blocks stands for
every dependency between them, and the reader sees the shape of the work before its details. Choose blocks so each one
can be named in a few plain words, such as "Clear the dead" or "Files", and so most dependencies run between blocks
rather than across many separate entries. A short sequence, about six entries or fewer, or one whose entries rarely
share what they need, may skip blocks and list its entries directly.

Each block is a `### <Letter>. <Block name>` heading, lettered in landing order, with a horizontal rule (`---`) before
every block after the first. It opens with one or two sentences saying what the block's entries have in common and why
the block sits where it does.

Each entry is a bold line, `**<n>. <slug>** (<points>)`, numbered in landing order across the whole file. An epic is
named by its slug as the `epics:` list writes it, and a slice by its `name:`. Then comes one to five sentences of prose:
what is true today, what changes, and why the entry sits where it does. Then, as bullets, only the lines that apply:

- `Depends on:` the earlier entries it needs, each by slug and with a short reason. An epic's slice may also depend on
  another epic or initiative by id. Leave the line out when it depends on nothing.
- `Check first:` a fact to confirm before the work starts.
- `Decide first:` a choice to make before the work starts.

An epic that has to land in two places, such as a first half early and a second half last, appears once per part as
`<slug>, part <n>`, and `epics:` lists it where its first part lands. A slice never comes in parts.

Sizes are rough relative points on the scale 1, 2, 3, 5, 8, 13, 20, one per entry. They compare entries with each other;
they are not estimates, and the work tracker owns any estimate it needs.

Write for a reader new to the work. Say what a thing is and what it does in plain words, and explain a system's name
where a reader may not know it. Prose carries the story; bullets carry only the dependency and check lines. Avoid the
tells in `planning:product-voice-tells` and `planning:engineering-voice-tells`, and words that stand in for a plain
verb, such as *unlock*, *leverage*, *enable*, and *track* for a stream of work.

```markdown
### B. Lend from home

Members can see and claim tools before they come in, once the catalog knows what is on the shelf.

**3. reservations** (8)

Today a member has to phone the shed to ask whether the ladder is in, and a volunteer walks the shelves to check. This
epic lets the member see the ladder's status at home and reserve a pickup window. It comes after availability because a
reservation is only as good as the shelf count it is based on.

- Depends on: availability, for the shelf count.
- Decide first: how long an unclaimed reservation holds a tool.
```

## Sequence map (planning:sequence-map)

The file ends with `## Story map`: one Mermaid `flowchart TD` that reads top to bottom, first entry at the top, and
stays narrow enough to read without scrolling sideways.

- **Blocks are subgraphs.** Each lettered block is a `subgraph` titled `<Letter>. <Block name>`, with `direction TB`.
- **Nodes match entries.** A node's id is `E<n>` for an epic or `S<n>` for a slice, and its label is
  `<n>. <short name> (<points>)`.
- **Arrows join blocks.** When anything in one block depends on something in another, one arrow joins the two blocks; no
  arrow runs from a single entry across blocks. Inside a block, arrows join entries only where order matters within it.
- **Every arrow is backed.** Each arrow has at least one `Depends on:` line behind it, and each dependency on another
  block is covered by a block arrow, directly or through the blocks between them.
- **Hidden links stack the map.** Chain the nodes inside each block in number order with hidden links (`~~~`) where
  arrows don't already set their order, and chain blocks that would otherwise sit side by side, so the map grows down
  instead of across. A `%%` comment says what the hidden links are for.

One sentence after the map says which blocks can run at the same time. A sequence without blocks draws plain nodes, with
an arrow per dependency and hidden links in number order.

```mermaid
flowchart TD
  subgraph A["A. Know the shelf"]
    direction TB
    E1["1. tool-catalog (5)"]
    E2["2. availability (8)"]
    E1 --> E2
  end
  subgraph B["B. Lend from home"]
    direction TB
    E3["3. reservations (8)"]
    E4["4. deposits (3)"]
    E3 ~~~ E4
  end
  A --> B
```
