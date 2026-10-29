# Hyperdot

Hyperdot helps AI agents prove that a Godot game still works, in GDScript or C#. One PowerShell 7 script detects the project,
installs the right Godot, builds, runs every test framework the project uses, plays UI flows, exports and launches the build,
and answers in **JSON an agent can read**. The agent is done when `test -Json` says `ok: true`, not when it says so.

It runs on your Windows machine and, packed into a workflow, on GitHub Linux runners. Targets: Godot 4.7.2 (mono), .NET 8,
PowerShell 7.6+. Licence: Apache-2.0.

The full documentation lives in the repository's [`docs/`](https://github.com/nick-vas/hyperdot/tree/main/docs) folder and on
the project site; this wiki is the short version.

## Start

```powershell
# in your game's folder, with the kit checked out next to it
pwsh path/to/hyperdot/ci/godot/hyperdot.ps1 doctor -Project .
pwsh path/to/hyperdot/ci/godot/hyperdot.ps1 test -Project . -Json
```

`init` copies the instructions, the skills and the workflow into a game (`init -Agents`), or turns the kit on as a Claude Code
plugin (`init -Plugin`). [`docs/usage.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/usage.md) walks through it, and
`Initialize-HyperdotGame.ps1` does the setup in one run from local copies of the kit and Godot.

## Commands

All take `-Json`; the output contract is [`docs/json.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/json.md).

| Command | What it does |
|---|---|
| `test`, `build`, `export` | Run the game's tests (GUT, gdUnit4Net, GoDotTest, xUnit, NUnit, MSTest), build it, export it and launch the export |
| `setup`, `detect`, `doctor` | Install Godot, find the project, check it (store art, add-ons, licences, Steam files, repository hygiene) |
| `init`, `plan`, `status` | Copy the kit into a game, keep the A-to-Z plan and its tasks, collect everything known about where the game stands |
| `bench`, `shot`, `soak`, `deck` | Frame times and draw calls, screenshots (colour vision, locales), long-run memory, the Steam Deck check |
| `audio`, `sfx`, `credits`, `playtest`, `telemetry` | Loudness of sounds and the mix, a sound synth, the credits file, playtest heat maps, the kit's own run history |
| `help` | Writes this overview as a Markdown page (`docs/kit-help.md` in a game) |

## Skills

The skills are short instructions an agent loads when a task matches, checked against the real commands. By area:

- **The loop:** `godot-test-loop`, `godot-verify-before-done`, `godot-diagnose`, `godot-pitfalls`, `godot-automation-hooks`.
- **Plan and design:** `godot-game-plan`, `godot-game-design`, `godot-playtest`, `godot-progression`, `godot-narrative`, `/game`, `weekly-review`.
- **Code:** `godot-patterns`, `godot-math`, `godot-algorithms`, `godot-procgen`, `godot-game-ai`, `godot-data`, `godot-saves`, `godot-input`, `godot-determinism`, `godot-xr`.
- **Feel and look:** `godot-juice`, `godot-camera`, `godot-animation`, `godot-shaders-vfx`, `godot-asset-pipeline`, `godot-audio`.
- **UI:** `godot-ui-flows`, `godot-ui-accessibility`, `godot-localization`.
- **Shipping:** `godot-steam`, `godot-store-page`, `godot-export-release`, `godot-release-readiness`, `godot-legal`, `godot-mobile-web`, `godot-console-cert`.
- **Online:** `godot-multiplayer`, `godot-servers`, `godot-anti-cheat`.

[`docs/help.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/help.md) lists every one with its trigger.

## The plan and its GitHub Project

`plan` keeps `plan/plan.json`: phases with gates, and tasks in the columns Backlog, Design, To Do, Doing, Testing and Done.
Task progress can be mirrored to a GitHub Project:

```powershell
gh auth refresh -s project                  # once: the GitHub CLI needs the project scope
pwsh .../hyperdot.ps1 plan -Do sync -Board @me
```

That makes a private project titled "<game> plan" with a **Column** field, links it to the game's repository and puts every task
on it. Later syncs move tasks and items both ways. With the plugin, a Stop hook repeats the sync after a turn that changed the
plan (`HYPERDOT_PROJECT_SYNC=off` turns it off). Set the project's Board view to group by Column once; the CLI cannot do that.
Details: [`docs/plan.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/plan.md). The sync is experimental: it has met only
a stand-in `gh` so far.

## Add-ons and tools

[`docs/addons.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/addons.md) records the popular Godot add-ons and
GDExtensions as read from their repositories (licence, newest tag, Godot and C# support) and what `doctor` checks.
[`docs/dialogue-tools.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/dialogue-tools.md) compares dialogue tools, and
[`docs/awesome-lists.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/awesome-lists.md) says what was taken from the
awesome lists.

## Steam

[`docs/steam.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/steam.md) holds the Steamworks facts (SDK release notes
1.59 to 1.65, Auto-Cloud, rich presence, Steam Deck) with their sources, and
[`docs/store-and-legal.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/store-and-legal.md) the store page, release dates
and legal rules. `doctor` checks the store art, trailers, tags, privacy policy and Steamworks files in a game.

## What was and was not tested

The self-tests in `tests/` run on every pull request; [`docs/coverage.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/coverage.md)
maps each command, error code, skill and workflow job to the tests behind it, and the README's status table says what is verified,
what ran only against a stand-in (the GitHub Project sync), and what was never run (macOS and iOS exports, a real GPU).
Plans and open items: [`docs/roadmap.md`](https://github.com/nick-vas/hyperdot/blob/main/docs/roadmap.md).
