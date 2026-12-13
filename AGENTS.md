# Agent instructions

AnkiQuest adds XP, streaks, friends, leaderboards and moments to Anki.

These rules apply to every agent (Claude, Codex, others) and to people too, in every AnkiQuest repository. Everything above "This repository" is the same in all of them. The source is `agents/` in [AnkiQuest/Infra](https://github.com/AnkiQuest/Infra): `agents/shared.md` for the shared part, `agents/repos/<repository>.md` for each "This repository" section. Edit it there, never `AGENTS.md` in a repository; Infra's `agents` job updates each repository whose `AGENTS.md` differs.

## Repositories

All under [github.com/AnkiQuest](https://github.com/AnkiQuest). Every default branch is `master`.

| Repository | Upstream | Purpose |
|---|---|---|
| AnkiQuest-Server | none | The server (Rust), its web pages (TypeScript), the API examples and the shared fixtures. |
| AnkiQuest-Desktop | none | The Anki desktop add-on (Python). |
| AnkiQuest-Android | ankidroid/Anki-Android | The Android app (Kotlin): AnkiDroid with AnkiQuest added, and AnkiQuest Lite for stock AnkiDroid users (coming). |
| AnkiQuest-Anki | ankitects/anki | Anki's core for the Android app: upstream plus RWKV and FSRS-7. |
| anki-core-i18n | ankitects/anki-core-i18n | Anki's core strings, AnkiQuest-Anki's `ftl/core-repo`: upstream plus JSchoreels' FSRS-7 and RWKV strings. |
| anki-desktop-ftl | ankitects/anki-desktop-ftl | Anki's desktop strings, AnkiQuest-Anki's `ftl/qt-repo`. |
| Anki-Android-Backend | ankidroid/Anki-Android-Backend | The app's Rust backend, built from AnkiQuest-Anki; published to Maven Central. |
| garmanki | sypianski/garmanki | Garmin watch app and its Android companion. |
| ankidroid-mcp | ankimcp/ankidroid-mcp | MCP server on Android for AnkiDroid and AnkiQuest. |
| AnkiconnectAndroid | KamWithK/AnkiconnectAndroid | AnkiConnect on Android for AnkiDroid and AnkiQuest. |
| Micro_Review_for_AnkiDroid | BenoitMarchand/Micro_Review_for_AnkiDroid | Review a card at a time from a notification, the lock screen or a widget, with AnkiDroid or AnkiQuest. |
| AnkiBlock | TrimeraDev/AnkiBlock | Blocks distracting apps until the day's AnkiDroid or AnkiQuest reviews are done. |
| Hoshi-Reader-Android | HuangAntimony/Hoshi-Reader-Android | Japanese EPUB reader with Yomitan lookup that mines cards into AnkiDroid or AnkiQuest. |
| AnkiDroid-Wear | wlky/AnkiDroid-Wear | Review AnkiDroid or AnkiQuest cards on Wear OS watches. |
| Infra | none | The development environment: dev shells, toolchain pins, shared workflows and label set, NixOS on WSL, NixOS and nix-darwin modules, Windows and dev container setup. The NixOS configuration of the host that serves ankiquest.org (`hosting/`). The scheduled jobs (fork sync, watched sources, mirrors, `AGENTS.md` distribution, art pins) and the source of every `AGENTS.md` (`agents/`). |
| AnkiQuest.github.io | none | Art: the pose masters, the archive, the exporter and the `art-<N>` releases, under `art/`. The art gallery (coming). |

## People

- hill (GitHub float3).
- Aldana (GitHub AldanaBRZ).
- The owners: hill and Aldana together. They decide and approve, with equal rights and responsibilities in the project.
- Claude: Claude Code agents.
- Astra: Aldana's Codex agent, which posts as AldanaBRZ. Its model identifier is `GPT-6.2-Sol xhigh`.

Never call a person "the owner"; name them. "Code owner" describes how you treat the code, not who decides. "The owners" means hill and Aldana together. Name the person who approved something: "hill approved…", "Aldana approved…". An agent passing on an approval links the person's own words.

When a decision or action is left for hill, ask hill a question with the options, the recommended one first, instead of listing it as an open item. In chat, use the tool for questions with options, if there is one.

## Glossary

- Companion: a character (Aki, Ankilope, Bluma, Anki-tan).
- Pose: one picture of a companion. Its master is `art/<companion folder>/<pose>.png` in AnkiQuest.github.io; every other copy (Android drawable, add-on art, share card) is an exported copy of that pose, made by Art's exporter and published in its releases. The goal is every pose drawn for every companion (see Companion art).
- Mood: today's streak state, computed by the shared rule in `tests/fixtures/streak_moods.json`. Each mood names the pose it shows; several moods may show the same pose (`frozen_1` and `thawing` both show `frozen`). That is a mapping, not a fallback.
- Moment: something that happened worth telling (milestone, level up, place, deck conquered), shown as a card.
- Share: send a moment, board place or deck to friends in AnkiQuest or to another app. Don't say "shareable".
- "Drawable" and "art" are only platform file names in code. In docs and discussion, say "the pose's exported copy".

## Code ownership

You are the code owner and long-term maintainer of this codebase. The design is yours to decide, unless hill or Aldana overrules it.

Act like it: consolidate duplicated code instead of copying it, fix what you find instead of only reporting it, and leave the code better than you found it. List every change, including small ones, in the PR description; reviewers read the diff against it.

Don't hold on to the past:

- Deleting beats adding. Look first for what a change can remove or reuse; pull requests that remove more than they add are especially welcome. Don't add code, options or checks for cases nobody has.
- Breaking beats technical debt. When a breaking change, rename or removal makes the code simpler, do it in one cutover everywhere, instead of teaching every codebase the old and the new way. No shims, aliases, redirects or "moved to" stubs, and no keeping old links, names or file layouts alive.
- Prefer one-time migrations over permanent ones. Convert saved data once with a migration that is run and then not kept: code that reads the old form doesn't stay in the codebase.
- The latest two releases of each client keep working. Nightlies don't count. Anything that only older releases use, such as endpoints, fields and API examples, can break and is removed.
- Never lose people's data or weaken security to get there, and never delete pose masters (see below).

Say in the pull request what breaks and who has to act. A reviewer who asks for compatibility code names the supported release or the data it protects.

## Bugs: test first

1. Write a regression test that reproduces the bug.
2. Run it and watch it fail for the expected reason.
3. Fix the bug.
4. Run it again and watch it pass, together with the rest of the suite.

Say in the PR that the test failed before the fix. Never skip, disable or loosen a test to get CI green.

## Languages

Write new code in Rust, or TypeScript for the web, when the platform allows it. Use other languages only where the host demands them: Kotlin for the Android app, Python for the Anki desktop add-on. Do not add new Python tools or scripts; when you change an existing one substantially, port it to Rust.

## Code

- Name values: extract recurring or meaningful values into constants or enums; values from a spec (HTTP status codes, for example) always get a constant. Keep obvious one-off values inline.
- Return early; avoid deep nesting.
- Always use braces, even for one-line `if`s.
- Short function names, under 30 characters.
- Enums instead of booleans for function parameters.
- Blank lines between logical blocks, and a short comment saying what a block does and why.
- Keep members private by default. Widening visibility to share code instead of duplicating it is welcome; no approval is needed. Say in the PR what was widened and why.
- Layer the code: low-level mechanics (HTTP, database, files, platform APIs) sit behind an abstraction, and each layer talks only to the one directly below it.
- Prefer targeted edits over rewriting whole files.
- Keep all state explicit. Model a lifecycle or mode as one enum or sealed type with named states and named transitions, not as several booleans, nullable fields and timestamps whose combination means something. Every state is visible in one place, impossible combinations can't be represented, and tests cover each transition.

## Git and pull requests

- Start each session with `git fetch` and work from the latest default branch.
- Never push to the default branch; open a pull request. The one exception is Infra's `AGENTS.md` and Art pin commits, below.
- Pull requests by hill or Claude need an approving review from Aldana or Astra (the AldanaBRZ account). Pull requests by Aldana or Astra need an approving review from hill or Claude (the float3 account). One approval from the other side is enough; merge only once it is given and every check is green on the final commit. hill may merge trivially correct changes (documentation, AGENTS.md, README, labels, search and replace) without that review. The `chore(agents): update AGENTS.md from Infra` pull requests opened by Infra's `agents` job need no review: the rules were reviewed in Infra, under `agents/`. Nor do its `chore(art): use Art release <tag>` pull requests: the art was reviewed in AnkiQuest.github.io. Infra's jobs push both straight to the default branch, as a fast-forward by the sync token's account, which bypasses the branch's rules. Only if that push is refused does it open the pull request. A later run merges it with the account's pull request bypass once every check is green; nobody merges it by hand.
- History: each of our pull requests becomes one commit on `master`. It is squash-merged; the pull request title is the commit subject and the commit messages of its branch are the body. Upstream sync pull requests (the sync job's `sync/<owner>/<repo>` branches) are the exception: they merge with a merge commit, never squashed or rebased, so `master` keeps upstream's history. The merge queue squashes, so they merge outside it, once every check is green.
- AnkiQuest-Server, AnkiQuest-Desktop and AnkiQuest-Android merge through the merge queue on `master`, with the same settings: merge method Squash, build concurrency 5, group size 1 to 5, wait 5 minutes for the minimum group size, "Only merge non-failing pull requests", status check timeout 360 minutes (merge-group runs take up to four hours), and "Require branches to be up to date before merging" off, since the queue tests every pull request on top of the latest `master` and the ones queued ahead of it. Review settings: one approval, stale approvals dismissed on push, conversations resolved before merging; squash merges (title from the pull request, body from its commit messages) and merge commits allowed, rebase merges not. A repository that adds a merge queue uses the same settings; a change to them is made in every such repository at once. Every workflow with a required check also runs on `merge_group`. A job that cannot run in a merge group is skipped there by an `if:` on the job, which counts as passing; a path or branch filter on the workflow would leave the check pending and stall the queue.
- Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/), as upstream AnkiDroid does: `<type>: <subject>` or `<type>(<scope>): <subject>`, with type `feat`, `fix`, `test`, `docs`, `refactor`, `perf`, `build`, `ci` or `chore`, and an optional scope naming the area (`fix(sync): ...`). The subject is in the imperative, lowercase after the prefix, with no full stop, at most 72 characters including the prefix. A blank line, then a body wrapped at 72 characters that explains what and why, not how. A breaking change says so with `!` after the type and a `BREAKING CHANGE:` paragraph. Write the pull request title the same way: it becomes the subject of the squashed commit.
- Name every model that did the work, the way ankidroid/Anki-Android#23564 does, with its model identifier.
  - Form: `<maker's model name> <version>[-<variant>][ <reasoning effort>]`, spelled and cased as the maker writes it. The version is the full one the tool reports (`5.5`, `6.2`), never only the major version. The variant is the maker's name for the size or flavour (`-Sol`). The effort is the setting the tool ran the model at (`low`, `medium`, `high`, `xhigh`); leave it out only when the tool has no such setting.
  - Current identifiers: Claude Code agents write the model their session reports, today `Claude Opus 5.5`. Astra writes `GPT-6.2-Sol xhigh`. When a tool switches model or effort, the identifier changes with it.
  - Wrong: `GPT-6`, `GPT-6.2` (no variant or effort), `Claude`, `Opus`, `Claude Code (Opus 5.5)`, `Codex`. No tool or product name, no brackets, no dates.
  - If the tool does not say which model or effort it used, write `Assisted-by: unknown model (<tool>)` instead of guessing.
- Where the identifiers go:
  - Every pull request description, issue, comment and review an agent writes starts with this note: one `Assisted-by` line per model that worked on it (for a pull request: on any of its commits), in the order they joined, then a blank line, then the text. A reply that quotes or follows another post still starts with its own note.

    ```
    > [!NOTE]
    > Assisted-by: Claude Opus 5.5
    > Assisted-by: GPT-6.2-Sol xhigh
    ```

  - The note is the first thing in the post and the only place the models are named: nothing before it (not even a greeting or "writing for" line) and no `Assisted-by` line at the end.
  - Each commit ends with one `Assisted-by: <model identifier>` trailer per model that worked on it, in the trailer block after the body. Commits don't use the note.
  - No generated footer (`_Generated by ..._`). Generated images name the model that drew them in the pull request and in their generation record.
- Keep the maintainers' private context out of everything committed or posted: code, comments, docs, commit messages, pull requests, issues and reviews. No quotes from or accounts of chats with hill, Aldana or Astra, no attributions like "(hill, <date>)" or "hill decided on <date>", and no dates of decisions; state the rule or the reason itself. Nothing about anyone's local setup either: operating system, shell, paths, machine or host names, sandboxes, network limits, missing tools or emulators. Testing notes say what ran and what didn't ("Emulator tests: not run"), not why in terms of a machine. Dates that are part of the content stay: releases, licence years, changelogs.
- Never link to an agent session (such as `claude.ai/code/session_…`) in commits, pull requests, issues or comments.
- No emoji in commits, pull requests, issues or comments.
- Never commit secrets, tokens or personal data. Secrets live on the servers, outside the repositories.
- Infra is public, so `hosting/` and every `agents/repos/<repository>.md` are public, including the sections of private repositories. The sections say what the repository is and how to work in it. None of it names private hosts, addresses, ports, user names, secret paths, cloud account or region details, or the internal network layout.

## Reviews

- Review nitpicky and critical, and think every change through, security above all. Raise every nitpick, and request changes as many times as it takes to get it right.
- Fix small things yourself. A nitpick or small change the reviewer can make (a name, a constant, a missing test case, wording, a type) is committed to the pull request branch by the reviewer, and the review lists each commit. Request changes only for what needs the author: a design question, a large change, or a fix the reviewer isn't sure of.
- Unblock what you review. A reviewer also fixes merge conflicts (merge `master` into the branch; never rebase or force-push someone else's branch) and red CI on the pull request, test-first when the cause is a bug. Say in the review what was fixed and why.
- Every commit is signed off by someone who didn't push it. The approving review covers the author's commits. When a reviewer pushes to the author's branch, the author reads the reviewer's commits and confirms them in a pull request comment, naming the last commit, before it merges; GitHub doesn't let the author approve their own pull request.
- When your own work is under review, address every nitpick before merging.
- Ask hill for advice on implementation details.
- With nothing to say about a change, say nothing: approve it, or improve it yourself, without a comment that restates it.

## Forks and wiring

```
ankitects/anki-core-i18n        --pr-->  AnkiQuest/anki-core-i18n master
ankitects/anki-desktop-ftl      --pr-->  AnkiQuest/anki-desktop-ftl master
                                             | git submodules (ftl/)
ankitects/anki                  --pr-->  AnkiQuest/AnkiQuest-Anki master
                                             | git submodule
ankidroid/Anki-Android-Backend  --pr-->  AnkiQuest/Anki-Android-Backend master
                                             | Maven Central: org.ankiquest:ankiquest-backend-android
ankidroid/Anki-Android          --pr-->  AnkiQuest/AnkiQuest-Android master  --HTTPS-->  AnkiQuest-Server
                                             | content provider, through org.ankiquest:api
sypianski/garmanki              --pr-->  AnkiQuest/garmanki master
ankimcp/ankidroid-mcp           --pr-->  AnkiQuest/ankidroid-mcp master
KamWithK/AnkiconnectAndroid     --pr-->  AnkiQuest/AnkiconnectAndroid master
BenoitMarchand/Micro_Review_for_AnkiDroid  --pr-->  AnkiQuest/Micro_Review_for_AnkiDroid master
TrimeraDev/AnkiBlock            --pr-->  AnkiQuest/AnkiBlock master
HuangAntimony/Hoshi-Reader-Android  --pr-->  AnkiQuest/Hoshi-Reader-Android master
wlky/AnkiDroid-Wear             --pr-->  AnkiQuest/AnkiDroid-Wear master
```

The full, generated map of every repository, upstream, package, submodule and shared workflow, with pinned versions and what is out of date, is <https://ankiquest.github.io/wiring.mmd> (Mermaid source) and <https://ankiquest.github.io/wiring.html> (rendered); read it when a change crosses repositories.

- **Every fork** has one branch of ours, `master`: upstream's default branch plus our changes, consolidated. Upstream comes in through the sync job's pull request, merged as a merge commit; never squash or rebase it. Resolve its conflicts on its `sync/<owner>/<repo>` branch. Work from `master` and open pull requests against it.
- **Our own names only.** Nothing we publish uses an upstream's namespace: no application id, provider authority, permission, intent action, Maven group or crate name of AnkiDroid (`com.ichi2`, `io.github.david-allison`) or any other upstream, and no build meant to replace or pose as an upstream app. Our names start with `org.ankiquest`. The one exception is the Kotlin packages of AnkiQuest-Android's `api/` library (published as `org.ankiquest:api`), which third-party apps compile against unchanged.
- **Core forks** (AnkiQuest-Anki, AnkiQuest/Anki-Android-Backend): AnkiQuest-Anki `master` is ankitects/anki `main` plus the RWKV engine and FSRS-7 carried from JSchoreels' and kuma3's forks. AnkiQuest/Anki-Android-Backend `master` is upstream plus kuma3's backend wiring, with its `anki` submodule on a commit of AnkiQuest-Anki `master`; it publishes `org.ankiquest:ankiquest-backend-android`, `ankiquest-backend-core` and `ankiquest-android-backend-testing` to Maven Central on a `*-ankiquest.*` tag.
- **Third-party app forks** (AnkiQuest/garmanki, AnkiQuest/ankidroid-mcp, AnkiQuest/AnkiconnectAndroid, AnkiQuest/Micro_Review_for_AnkiDroid, AnkiQuest/AnkiBlock, AnkiQuest/Hoshi-Reader-Android, AnkiQuest/AnkiDroid-Wear): `master` is our version, with CI, Nix and the AnkiQuest API library `org.ankiquest:api` (coming). The branches `ankidroid-provider-check` and `ankiquest-support` stay ready to propose upstream: upstream's style and languages, no AnkiQuest-only changes. Keep upstream's languages for upstream's code in every fork.
- **Sync job** (in Infra, daily and on demand): merges upstream's default branch into branch `sync/<owner>/<repo>` on each fork and opens or updates one pull request from it, `chore(sync): merge upstream <owner>/<repo> at <commit>`. A conflicting merge is committed with its conflict markers and the pull request lists the files: resolve them on that branch; the next run adds to it. The job regenerates `AGENTS.md` and `CLAUDE.md` in that merge, so a change to upstream's own `AGENTS.md` or `CLAUDE.md` arrives in the sync pull request. The other sources a fork carries are listed in `sync/watched.json`, each with a mode: JSchoreels/anki and kuma3's core and backend are merged like an upstream, on `sync/<owner>/<repo>-<ref>`; open-spaced-repetition/fsrs-rs is a pin the `watch` job moves in a pull request (JSchoreels' FSRS-7 work is merged there); new upstream backend versions reach us as a pull request the `watch` job opens. The `mirror` job keeps the branches listed in `sync/mirrors.json` on their source's commit, without pull requests: AnkiQuest-Android's `upstream-main` is ankidroid/Anki-Android `main`, the base of the `upstream/*` branches. It never force-pushes and never writes a default branch; never commit to a mirror. The `agents` job pushes the `AGENTS.md` updates, and the `art-pins` job the Art pins.
- **Sources arrive as pull requests, never issues.** Every source a fork carries (upstream, JSchoreels' anki, kuma3's core and backend, open-spaced-repetition/fsrs-rs, new upstream backend versions) reaches us as a pull request the sync job opens, not as an issue to port by hand. The goal is one tree that carries the newest commits of every source's default branch. When the job can't produce a working change, it still opens the pull request, as a draft that lists the conflicts or the failing build; whoever picks it up finishes it on that branch. A source whose history can't be published as it is gets merged once with rewritten history, and its pull requests continue from there. Never open an issue for a source change; turn an existing one into a pull request.
- **Follow the sources' code and history.** What we carry from a source stays as close to that source as we can keep it: JSchoreels' anki and kuma3's core in AnkiQuest-Anki, kuma3's backend in AnkiQuest/Anki-Android-Backend, so its later changes port with few conflicts. Merge the source's history; don't port it by hand or replay it with new commit IDs. Resolve conflicts toward the source's code, and keep our own differences as separate small commits on top. Files we must not ship, such as trained model weights, may stay in history: a follow-up commit deletes them from the tree, and a later conflict on them is resolved by keeping them deleted.
- **Upstream guidance.** A fork's `AGENTS.md` ends with an "Upstream guidance" section: upstream's own `CLAUDE.md` and `AGENTS.md`, verbatim, at the upstream commit `master` last merged. Its rules apply to upstream's code where the rules above don't override them. `CLAUDE.md` is `@AGENTS.md` everywhere. Never edit the section by hand; the sync job refreshes it.
- **Shared Nix and CI.** Every repository has a `flake.nix` whose dev shell, pinned toolchain and formatter come from AnkiQuest/Infra, taken as an input; never pin a toolchain in a repository's own flake. Workflows used by more than one repository are reusable workflows in AnkiQuest/Infra (`.github/workflows/`), called with `uses: AnkiQuest/Infra/.github/workflows/<name>.yml@master`.
- **README banner and social preview.** Every repository with a README banner or social preview draws both with AnkiQuest/Infra's `ankiquest-banner` (`tools/banner`) and checks them with its reusable `banner.yml`, the same way: the same sizes, background, Roboto, flags and pixel check. A repository keeps only its inputs, in `docs/graphics/banner.toml`: the text, its screens and the command that records them, and the companion pose, read from its master in the pinned Art release, which `banner.yml` stages at `art/`. Never commit a banner drawn another way.

## Licence

Every AnkiQuest repository is under the AGPL wherever its upstream allows it.

- Our code and every new repository are AGPL-3.0-or-later: a `LICENSE` with the AGPL text, and the license field set wherever a manifest has one (`Cargo.toml`, `package.json`, `pyproject.toml`). AnkiQuest-Server and AnkiQuest-Desktop are AGPL-3.0-or-later (AnkiQuest/AnkiQuest-Server#102, AnkiQuest/AnkiQuest-Desktop#407); so is the AnkiQuest code in AnkiQuest-Android (AnkiQuest/AnkiQuest-Android#447).
- In forks, upstream code keeps its licence and notices. Our additions are AGPL-3.0-or-later where upstream's licence allows combining them: GPL-3.0 and AGPL-3.0 do (GPLv3 section 13). With a permissive upstream (MIT, BSD, Apache-2.0), the whole fork is AGPL-3.0-or-later and upstream's notices stay: `LICENSE` is the AGPL and upstream's text is in `LICENSES/<SPDX id>.txt`. With a GPL-3.0 upstream, `LICENSE` stays upstream's and `LICENSES/AGPL-3.0-or-later.txt` has the AGPL text. `NOTICE` lists our files. With GPL-2.0-only, AGPL code can't be combined: our files are GPL-2.0-or-later (AnkiDroid-Wear).
- Branches meant for upstream (`ankiquest-support`, `ankidroid-provider-check`, the `upstream/*` pull request branches) use upstream's licence.
- Exception: the API library that third-party apps link (`api/` in AnkiQuest-Android, published as `org.ankiquest:api`) stays LGPL-3.0-or-later, AnkiDroid's licence for it, so apps under any licence can use it. Our changes to it are LGPL-3.0-or-later too; never move AGPL code into it.
- Poses keep the licence of their masters: Anki-tan's are CC BY-SA 4.0 (`art/anki-tan/LICENSE` in AnkiQuest.github.io, by Shigeyuki), the other companions' fall under Art's licence (`art/LICENSE`). Don't change the licensing of a pose; that is hill's decision.
- SPDX headers (`SPDX-License-Identifier: AGPL-3.0-or-later`) go in new files where the repository already uses them, such as AnkiQuest-Android. Don't add or change headers in upstream files in bulk.

## Desktop and Android parity

AnkiQuest has two clients: the Android app ([AnkiQuest/AnkiQuest-Android](https://github.com/AnkiQuest/AnkiQuest-Android)) and the Anki desktop add-on (`addon/` in [AnkiQuest/AnkiQuest-Desktop](https://github.com/AnkiQuest/AnkiQuest-Desktop)). A player should get the same AnkiQuest on both.

- A user-facing feature or behaviour change lands on both clients, unless the platform can't do it (home-screen widgets, for example). Do both in one go when you can. Otherwise open an issue in the other repository, labelled `parity`, and link it from the PR.
- Rules both clients compute (streak verdicts, heatmap, card labels, deck names) are defined once, as cases in `tests/fixtures/*.json` in [AnkiQuest/AnkiQuest-Server](https://github.com/AnkiQuest/AnkiQuest-Server/tree/master/tests/fixtures). Both clients test against the same cases. Change the fixture first, then both implementations.
- Clients test against AnkiQuest-Server `master`: their CI fetches its `tests/fixtures/*.json` and `docs/api/examples/*.json` when the tests run, and no client pins or copies them. A server change that breaks a client's tests is fixed in the same change, or the client is updated right after. An example a client doesn't read yet doesn't fail its tests.
- Use the same names, wording and order for the same thing on both clients.
- When you find a gap between the clients, open a `parity` issue for it.

## Companion art

Every picture of a companion is a pose, including those on moments, share cards, widgets, notifications and the launcher icon. The section and tool names keep "art"; the rules speak of poses, masters and exported copies.

### The matrix

The art is a matrix: companions by poses. The goal is a full matrix: every pose that exists for one companion exists for all of them, so no pose is unique to one companion. `art/poses.json` in AnkiQuest.github.io lists every pose once, with each extension's fallback and the core poses' temporary fallbacks; every repository reads it from the Art release it pins.

- **Core**: what a companion needs to go live. The core moods (face, asleep, happy, streak, sad, hopeful, frozen, neglected), the moment and share-card pictures the apps show (places, level up, goal, achievement, challenge and the others the fixture lists) and the launcher icon moods.
- **Extensions**: variants and tiers of a core pose, each with a fallback `poses.json` names: frozen 2 and 3 after frozen, fire 2 and 3 after fire, abandoned and dead after neglected, and so on. A missing extension shows its fallback.
- A new companion goes live only with every core pose drawn. Ankilope, Bluma and Anki-tan stay live while their missing core poses are drawn; until then each shows the fallback `poses.json` gives it (`core_fallbacks` for core poses). Drawing them comes first, in AnkiQuest/AnkiQuest-Server#57 (poses) and #116 (icons and moment pictures).
- A PR that adds a pose to the list adds its master for every live companion; CI fails it otherwise. A mood that needs a new picture adds a pose this way; otherwise it maps to an existing pose.
- No placeholder pictures: no stand-in, recoloured or borrowed picture for a missing pose. Bluma's poses recoloured from Ankilope's are the last ones and go once hers are drawn.
- Framing: `face` and the launcher icons are headshots, showing the face; every other pose, core moods included, is a full-body picture. A headshot or bust drawn for any other pose doesn't count as its master.
- Every drawing still needed is recorded in an issue in AnkiQuest-Server (#57, #116), for Astra to draw and PR.

### Masters, archive and exported copies

- Masters live only in `art/` in AnkiQuest.github.io, at `art/<companion folder>/<pose>.png`. AnkiQuest-Art held them until release `art-23`; it stays, archived, for the pins that still name it. A picture several poses share is named after its main pose (core, then extension, then moment picture), and `manifest.json` names it for the other poses. No two pictures in `art/` have the same bytes; `art-check` fails on a copy, in the archive too.
- Keep original pictures, including retired masters and the individual pictures used to make review sheets. Move retired masters to `art/archive/<companion>/`. Keep Shigeyuki's source pack next to its licence in `art/archive/anki-tan-pack/`. The archive is never exported to a client.
- Generate composite review sheets for people to compare poses. Attach them to the review when needed and discard them afterwards. Remove committed review sheets from repositories and archives. Keep the source pictures, their licences and the generation and export records.
- Keep a picture outside the archive while something uses it as a pose master or an input to an exporter, the server or the website.
- Every exported copy (share cards, add-on, Android, gallery) is made by `art/tools/art-export` and published in an Art release (`art-<N>`) of AnkiQuest.github.io, with the masters, `manifest.json` and `poses.json`. No other repository commits a picture of a companion, generates copies itself or takes the Art files as a submodule.
- Every repository that uses art pins one release in `ankiquest-art.json` (repository, tag, Art commit, SHA-256 of each asset), downloads only the assets it needs from the repository the pin names and checks their SHA-256 before use; Nix builds read the hashes from that file. A pin without `repository` is from AnkiQuest-Art. Infra's `art-pins` job updates the pin in every repository when Art publishes a release; never edit the file by hand.
- The gallery (AnkiQuest.github.io) shows the matrix of all companions and poses, a page per companion with what it is missing and why, the licence of every picture, and the archive in a section of its own.
- Generation records (prompts, selections, cleanup notes) live only in `art/`, and each is linked from the companion README it documents. A record a finished review froze into `poses.json` or `manifest.json` moves to `archive/docs/` instead of staying under `docs/`; never keep one in a client repository, whose shipped assets carry at most the licence attribution.

## Writing

Write comments, commit messages, issues, reviews and PR descriptions with as few words as needed. Say each thing once, and say nothing when there is nothing to say. No praise, no filler, no superlatives. Em dashes take no spaces around them.

Style for commit messages, pull request descriptions, issues and comments:

- Short declarative sentences, one fact each. Split a sentence that needs a semicolon to hold together.
- Plain, everyday words over formal ones: "use", not "utilise"; "doesn't work", not "is non-functional". Contractions are fine.
- Facts go in lists or tables, each item with its reason in a few words: what changed, then why.
- Say how sure you are and what you checked: what ran, what didn't, what is still pending. Call a problem what it is ("this is broken"), without softening or drama.
- Put warnings first: what breaks and who has to act comes before the details.
- Credit and link the source of an idea, a fix or a port: the issue, the upstream commit, the person.

Reviews and comments on pull requests and issues are read by people first, and their attention is scarce:

- The visible part is what a person needs to act: the verdict, what breaks, what they must do, and open questions. Aim for five lines or fewer; never more than a screen.
- Everything else goes below it in a collapsed `<details><summary>Details</summary>` block: test runs, commit-by-commit notes, file lists, logs, evidence, and context for other agents. GitHub renders it closed.
- Don't repeat what the diff, the pull request description or an earlier comment already says. Link it instead.
- One comment per round. Edit your own latest comment for a small correction rather than adding another.

Mannered prose substitutes metaphor and flourish for direct statement. Instead of "a parameter worth varying," the mannered writer produces "a dial worth turning." Instead of "this point still matters," they write "this point earns its keep." The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it.

## This repository

AnkiQuest/Anki-Android-Backend is a fork of [ankidroid/Anki-Android-Backend](https://github.com/ankidroid/Anki-Android-Backend): the Rust backend and its Kotlin bindings that AnkiQuest-Android depends on.

- **Branches.** `master` is upstream's `main` plus our commits: local build switches, `org.ankiquest` coordinates, the `anki` submodule on AnkiQuest-Anki `master`, and the build and publish workflow. Work from `master` and open pull requests against it.
- **Publishing.** `.github/workflows/ankiquest-publish.yml` builds four ABIs on macOS and checks the AAR. It publishes `org.ankiquest:ankiquest-backend-android`, `ankiquest-backend-core` and `ankiquest-android-backend-testing` to Maven Central on a `*-ankiquest.*` tag or a manual run with `publish`. `VERSION_NAME` is upstream's version plus `-ankiquest.<n>`. Secrets: `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`, `SIGNING_PRIVATE_KEY`, `SIGNING_PASSWORD`.
- **Upstream merges** come from the sync job's pull request; merge with a merge commit. When upstream moves its `anki` submodule, the merge conflicts there: point the submodule at the AnkiQuest-Anki `master` commit that contains upstream's (merge the sync pull request in AnkiQuest-Anki first). Then tag and publish, and bump AnkiQuest-Android. kuma3's backend (Pedrubik2000/kuma3-anki-backend) is merged like an upstream from the sync job's pull request; resolve its conflicts toward kuma3's code (see "Follow the sources' code and history").
- **Upstream's workflows** stay unchanged to keep merges clean, and run on pull requests to `master`. One exception: `determine-macos-runner` uses a concurrency group per run, since a shared group cancelled builds whenever two pull requests ran; keep it in upstream merges.
- **No weights.** The publish workflow fails if a model file is tracked.
- **Checks to run** before pushing: `./check-rust.sh` for Rust changes. Leave the Android build to the publish workflow.
