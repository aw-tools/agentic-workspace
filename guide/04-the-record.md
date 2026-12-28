# The record

The record is the set of files under `context/` that carry what a session knew.

## Kinds and classes

A file in the record opens with a short header, called frontmatter, that names
its kind and its status. The kind says what the file is. The status says where
it is in its life. The registry derives a third property, the class, from the
kind, so the frontmatter does not name the class.

The class decides the file's lifetime. There are four:

- Standing: answers what is true now. Every update rewrites it in place. Its
  states are `live` and `retired`.
- Binding: answers what was decided and why. An entry's decision and its reason
  never change. New content goes at the end of the file. Its states are `active`
  and `superseded`.
- Episodic: governs one stretch of work and loses its authority when that work
  ends. Its states are `open`, `closed`, and `compacted`.
- Ephemeral: serves a single exchange between sessions and is worth nothing
  afterwards. Its states are `open`, `graduated`, and `expired`, and in either
  terminal state the file leaves the working tree.

The template ships nine kinds:

- `state` and `doctrine` are standing.
- `decision` is binding.
- `spec`, `plan`, and `ledger` are episodic.
- `handover`, `report`, and `probe` are ephemeral.

A workspace may add kinds, because the contract leaves their names open.

## The standing files

`STATE.md` is the state file, the one standing file every session reads whole.
It holds one item per live thread of work. Each item has four fields: now, next,
blocked, and the path of the ledger that holds the detail. Each item heading
carries the date it was last rewritten.

The file also holds an ordered list of what to pick up next, one line per item.
The registry caps four things so the state file stays readable:

- the number of items;
- the length of each field;
- the length of the next list;
- the days an item may go without a rewrite.

A grown workspace raises a cap in the registry, in one line.

`FINDINGS.md`, the findings file, holds facts about the environment that a
session checked: which tool version is on which machine, what a sandbox forbids.
A fact goes there only once verified. `NOTES.md` holds friction and observations
that have no home yet.

## The decision register

`DECISIONS.md` is the one binding file. Each entry has a number, the decision,
the reason that carried it, and one line per alternative set aside. An
alternative set aside stays open, so a later entry may take it up. Entries are
added at the end and never renumbered, so a citation such as "decision 40" means
the same thing forever.

A decision still being argued is a draft, kept in the ledger of the engagement
that raised it, or in `NOTES.md`. It enters the decision register once its
question settles and you confirm it. A decision entered while still argued needs
more entries to correct it, because the register only grows.

Before entering a decision, the agent shows you the entry as it would stand. It
also says in one line why the decision passes the four tests that make it worth
an entry. `artefacts.md` states the tests and the form an entry takes.

## Supersession marks

A change to an earlier entry, wholly or in part, is a new entry. A supersession
mark is a label on an entry that names the entries it relates to, and nothing
else. The marks link the two entries.

If entry 41 changes entry 40, entry 41 carries `**Supersedes:** 40.`. Entry 40
gains `**Superseded by:** 41.`. A reader who reaches 40 first then knows to read
41 before relying on it. Anyone may add a mark to any entry, old or new, because
a mark changes nothing the entry decided.

A workspace must opt into the marks before it uses them. After the opt-in, the
lint checks only that marks agree, so an unmarked contradiction passes. Whoever
enters a superseding entry therefore marks both entries in the same commit.
[Chapter 5](05-the-contract.md) says how a workspace opts in.

## Engagements

An engagement is one piece of work with a start and an end. It has a directory
under `context/engagements/`, and an entry in the registry. The entry says
whether the engagement is open or closed, and which standing areas of
responsibility its work counts against, called its remits. Inside the directory,
every file is named by its kind and a slug, such as `plan-milestone.md`.

An engagement holds:

- A plan: the units of work, their dependencies, and their acceptance criteria.
- A ledger: the log of what ran and what it showed, including the command and
  its output, pasted verbatim. "Tests pass" without output is not a record.
- Handovers and reports: the instructions that launch a worker on one unit of
  work, and the result that comes back.

Closing an engagement closes its plan and ledger in the same commit, and moves
its directory to `context/archive/`. The handovers and reports are gone by then,
because they graduated as they were consumed.

## Graduation is deletion

An ephemeral file graduates when what it held reaches a durable file: a ledger
entry, a decision, a line in the state file. The same commit that records that
residue deletes the file. The record therefore holds only what still describes
the present. A reader never has to ask whether a file is live.

Nothing is lost, because git keeps every version of every file. To recover a
deleted file, run:

```sh
git log --diff-filter=D --name-only
```

## The lint

`aw lint` runs on every commit through the pre-commit hook. It reads the
registry, then checks every staged Markdown file that is not exempt:

- that the frontmatter is present;
- that the kind is registered;
- that the status belongs to the kind's class;
- that the filename matches the kind;
- that a closed engagement holds no open plan or ledger.

It also checks the state file's caps. A commit that fails is refused.

The files under `attachments/` are exempt, and so is any path that
`.awlintignore` lists. The template's copy lists every `README.md`.

The registry is two files. `artefacts.toml` is the machine authority: the
classes, their states, each kind's class and naming rule, the state file's caps,
and the engagement register. `artefacts.md` is the prose beside it, giving each
kind's purpose and template.

[Chapter 5](05-the-contract.md) explains the contract these rules come from.
