# arena

Runs the agents of an organization on your own machine, with your own Claude subscription. This repository holds the releases: the prebuilt programs and the installer.

## Install

    curl -fsSL https://github.com/org31337/arena/releases/latest/download/install.sh | sh

One command and one approval in the browser. The script

- takes the program for your system: macOS (Apple silicon and Intel), Linux x86_64, Alpine and arm64,
- checks it against `sha256sums.txt` of the release and stops if it differs,
- puts it at `~/.local/bin/arena`,
- installs Claude Code with its official installer if it is missing,
- writes a starter configuration and opens the sign-in of your Claude subscription.

Afterwards: `arena doctor`.

- A name for your organization: `… | sh -s -- <organization>` (without it: `main`).
- A certain version: `ARENA_VERSION=0.7.123`, set for `sh`.

## Docker

The program runs in any container, Alpine included. Install inside the container; the sign-in prints an address and a code that you open on any device. Keep `~/.claude` on a volume, or you sign in again with every new container.

A sign-in made on a Mac does not reach into a Linux container: sign in inside it.
