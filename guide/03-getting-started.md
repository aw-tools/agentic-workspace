# Getting started

## Before you start

`aw` relies on three tools on your machine:

- git.
- garden, version 2.6 or later. `aw bootstrap` hands the cloning of members to
  it. Homebrew installs it with `aw`. Otherwise install it from
  https://github.com/garden-rs/garden.
- dprint, the formatter the pre-commit hook runs. Install it from
  https://dprint.dev/install/ or with `brew install dprint`.

`aw doctor` checks git and garden and says what is missing. It does not check
dprint. Workspace scripts also use `sh` and `awk`, which macOS and Linux
provide.

## Install the tool

With Homebrew:

```sh
brew install aw-tools/tap/aw-cli
```

The formula is named for the project; the command is `aw`. `brew upgrade` moves
you to a newer release.

Without Homebrew, the latest release at
https://github.com/aw-tools/aw-cli/releases/latest carries five archives. Pick
the one that matches your machine:

| Your machine                           | Archive                                |
| -------------------------------------- | -------------------------------------- |
| Mac with Apple silicon                 | `aw-aarch64-apple-darwin.tar.gz`       |
| Mac with an Intel processor            | `aw-x86_64-apple-darwin.tar.gz`        |
| x86-64 Linux, most distributions       | `aw-x86_64-unknown-linux-gnu.tar.gz`   |
| x86-64 Linux with musl, such as Alpine | `aw-x86_64-unknown-linux-musl.tar.gz`  |
| 64-bit Arm Linux                       | `aw-aarch64-unknown-linux-musl.tar.gz` |

Download it together with the checksums file, check it, and put the binary on
your path. Set `target` to the middle part of your archive name:

```sh
target=x86_64-unknown-linux-gnu
base=https://github.com/aw-tools/aw-cli/releases/latest/download
curl -LO "$base/aw-$target.tar.gz" -O "$base/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing
tar xzf "aw-$target.tar.gz"
mkdir -p ~/.local/bin
install -m 755 aw ~/.local/bin/aw
```

On macOS the checksum command is `shasum -a 256 -c SHA256SUMS --ignore-missing`.
The rest is the same.

A browser download marks the archive as quarantined on macOS, and the binary
then refuses to start. Clear the mark with `xattr -d com.apple.quarantine aw`.
The `curl` command above leaves no mark.

Building from source needs a Rust toolchain at 1.85 or later. Install it with
rustup from https://rustup.rs, which gives you `cargo`:

```sh
cargo install --git https://github.com/aw-tools/aw-cli aw-cli
```

Check that the binary is on your path:

```sh
aw --version
```

A "command not found" means the directory holding `aw` is missing from your
`PATH`. Add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile and
open a new terminal.

## Create the workspace

Pick a name. By convention the directory ends in `.workspace`, and the name
recorded in the manifest is the directory name without that suffix.

```sh
aw init myproject.workspace
cd myproject.workspace
```

`aw init` clones the template at its latest stable release, checks that it has a
deny-all `.gitignore` and a manifest, and runs `git init`. The manifest records
which release the workspace is on. It makes no commit. The first commit is
yours, so that you see what the workspace tracks before anything is recorded.

## Add the members

Clone the repositories you work on together into the workspace. Then adopt each
one:

```sh
git clone git@github.com:you/myrepo.git
aw adopt myrepo
```

`aw adopt` adds the checkout to the manifest, `workspace.toml`, with its remote
and its checked-out branch. [Chapter 8](08-adding-layers.md) shows an entry
written by hand.

## Bootstrap

```sh
aw bootstrap
```

`aw bootstrap` applies the manifest's configuration to each member and links the
members' skills. On a new machine it clones the missing members.

`aw bootstrap` also turns on the pre-commit hook. The hook refuses a commit that
dprint or the lint rejects.

Then look before you commit:

```sh
git status --porcelain
git ls-files
```

`git ls-files` lists every file the workspace tracks. If a member's file
appears, the `.gitignore` is wrong and you stop here. When the list is only the
layer, make the first commit.

## Choose a remote

A remote is optional. Without one the record lives on one machine and is durable
only there. Add one if you want the record on more than one machine, or want a
copy that survives the machine.

Choose the host for the record. The code's host is not the default. The record
holds more than the code shows, such as client names, people, and alternatives
set aside. Pick a host you would trust with the whole record:

- A workspace for personal or public work suits a hosted private repository.
- A workspace that names clients, machines, or people belongs on infrastructure
  you control.

Decide before the first push. Switching later is one remote change, but the
history already pushed stays on the old host.

## Check the environment

```sh
aw doctor
```

`aw doctor` runs these checks in order and prints a remedy under each one that
fails or warns:

- git is installed, and garden is at version 2.6 or later;
- `garden.yaml` and the trees file `aw` generates are present;
- the pre-commit hook is turned on and in place, when the workspace has a
  `.githooks/` directory;
- agent memory is off;
- each member's remote is reachable and holds the member's branch;
- the directory at the workspace root where each agent finds its skills is
  present;
- every skill directory and skill the manifest names exists;
- no skill link is broken.

The agent memory check only warns. `aw doctor` reads the workspace's own
`.claude/settings.json` and warns unless that file is absent or sets
`autoMemoryEnabled` to `false`. `aw status` reports the same finding. The
template's copy sets the key, so a fresh workspace prints no warning.

Keep agent memory off. A memory lives on one machine and in one tool, outside
the record. Yet the agent loads it into every session as if it were a rule.

The check reads the setting only, so it never sees memories an agent already
stored. On each machine, ask the agent to sort its memories of the workspace and
its members. It moves what still matters into the record and deletes the rest.

For each member, `aw doctor` also says whether that member states its own rules
for how work lands. That line is information only.

## The first session

Open the workspace in your agent. The agent reads `AGENTS.md`, which sends it to
the state file. The state file holds only its skeleton at this point. The first
session's job is to fill it: what is live, what comes next, what is blocked.

Before it reads anything, a session refreshes:

```sh
aw sync
aw status
```

`aw sync` fetches the workspace and every member. `aw status` reports each
repository's position against its remote and whether its working tree is clean.
A session never asserts a repository's state from memory.

`aw fast-forward` brings members that fell behind up to date. It fetches, then
moves only the members safe to move, and reports the rest.
`aw fast-forward --help` lists what makes a member safe to move.

At the end of the session, the agent rewrites the state file to say where things
stand, commits the layer, and pushes it. The next session, on any machine,
starts from that commit.

[Chapter 4](04-the-record.md) explains the record in full: what goes in each
file and why.
