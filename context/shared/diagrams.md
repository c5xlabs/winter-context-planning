# Diagrams

Pictures that help a reader understand an initiative, an epic, its requirements, or its spec.

## Diagrams folder (planning:diagrams)

Any work folder, project folder, or repo root may have a `diagrams/` folder beside the documents it supports. Draw
diagrams when someone asks for them; their absence is never a gap or a finding.

Like research, a diagram informs and never binds. Its facts come from the documents it supports, and where they
disagree, the document wins. A fact the drawing turns up goes to its home first. The change that overtakes a diagram
redraws or deletes it (`planning:change-in-place`).

Each diagram is one file named by its subject, and the document it supports links to it. A diagram that is itself part
of a document, such as a spec's sequence diagram or a sequence's story map, stays inline there.

## Drawing a diagram (planning:diagram-authoring)

If the `diagram-design` skill ([cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)) is
available, use it and save its output in `diagrams/`.

Otherwise, choose whichever suits the subject: Mermaid in a Markdown file, the usual choice, or a self-contained HTML
file when interaction or layout Mermaid can't manage would help the reader. The rest is your judgment.

Either way, the repo keeps only the finished diagram and never names the tool that drew it
(`planning:repository-entry`).
