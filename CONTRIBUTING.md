# Contributing to SlateOS

Thanks for helping. This guide answers the questions people ask the most:
where to go, which repository, which branch, and what happens to your change
after you open a pull request. Read it once from top to bottom; after that,
the [short version](#the-short-version) is enough.

## The short version

1. Fork the repository on **GitHub** (`github.com/Slate-Inside/<repo>`).
2. Make a branch **from `dev`**, never from `main`.
3. Change one thing, test it, and add a line to `debian/changelog`.
4. Open a pull request with **base: `dev`**.
5. A maintainer reviews it. Once it is merged, it ships in the **Dev**
   channel of Slate Update, then Beta, Public Beta and Stable.

## Where to go

| I want to… | Go to |
|---|---|
| Ask a question or get help | Discord, `#help` forum: [www.slateinside.com/discord](https://www.slateinside.com/discord) |
| Report a bug | An issue on the right repository (see [below](#reporting-a-bug)), or the `#bugs` forum on Discord |
| Suggest an idea | Discord, `#ideas` |
| Talk with the developers | Discord, `#development` |
| Change code, a translation, an icon | A pull request on GitHub, against `dev` |
| Join the team, or get the Beta or Dev channel | [slateinside.com/en/join](https://slateinside.com/en/join/) |
| See what's new | [slateinside.com/en/whats-new](https://slateinside.com/en/whats-new/) |
| Report a security problem | Privately, by mail to bonjour@slateinside.com. Never in a public issue |

## Which repository

| If it's about… | Repository |
|---|---|
| The live USB, the installer, the first start | [`installer`](https://github.com/Slate-Inside/installer) |
| The image, base packages, default settings, publishing | [`iso`](https://github.com/Slate-Inside/iso) |
| Colours, icons, wallpapers, taskbar, Start menu, sign-in screen | [`theme`](https://github.com/Slate-Inside/theme) |
| Slate's builds of the desktop (KDE Plasma) and their patches | [`desktop`](https://github.com/Slate-Inside/desktop) |
| Slate Explorer (files) | [`files`](https://github.com/Slate-Inside/files) |
| The Settings app | [`settings`](https://github.com/Slate-Inside/settings) |
| Slate Store | [`store`](https://github.com/Slate-Inside/store) |
| Slate Update and Slate Insider | [`update`](https://github.com/Slate-Inside/update) |
| Terminal, Notepad, Task Manager, Calculator and other small apps | [`apps`](https://github.com/Slate-Inside/apps) |
| ZIP, 7z, RAR and other archives | [`archive`](https://github.com/Slate-Inside/archive) |
| Slate accounts | [`account`](https://github.com/Slate-Inside/account) |
| The kernel | [`kernel`](https://github.com/Slate-Inside/kernel) |
| Slate Community, the chat | [`community`](https://github.com/Slate-Inside/community) |
| The user guide | [`handbook`](https://github.com/Slate-Inside/handbook) |
| slateinside.com, and the Discord support assistant | [`website`](https://github.com/Slate-Inside/website) |
| The Discord bot (map of its parts) and the mirror tools | [`bot`](https://github.com/Slate-Inside/bot) |

Translations go in the repository of the app you translate: Settings
strings in `settings`, Explorer strings in `files`, and so on. One pull
request per repository.

Not sure? Ask in `#development` before you start. It saves you a rewrite.

## GitHub, git.slateinside.com and the mirrors

Today, **GitHub is where pull requests go.** The same code is copied, commit
for commit, to git.slateinside.com (our own server), Codeberg, GitLab and
dl.slateinside.com/git. Those copies are **read-only**: a pull request or a
push there is overwritten at the next sync. Clone from any of them, but
open your pull request on GitHub.

git.slateinside.com will become the main place later. When it does, this
guide and the Discord will say so; until then, nothing changes for you.

## The branches

| Branch | What it is | Can you open a PR to it? |
|---|---|---|
| `dev` | Where work lands. Everything starts here | **Yes, always this one** |
| `main` | What Stable users have | No. Maintainers move it forward |
| `hotfix/*` | An urgent fix for a released version | Only if a maintainer asks you |

The most common mistake is a pull request from your fork's `main` into our
`main`. It gets stuck, because `main` only receives what already went
through `dev`. If you did that, click **Edit** next to the PR title and
change the base to `dev`.

## Set up, once

You need a GitHub account and git. The easiest place to build and test is
SlateOS itself, or Ubuntu 26.04 in a virtual machine.

    # 1. fork the repository on GitHub (Fork button), then:
    git clone https://github.com/<you>/settings
    cd settings
    git remote add upstream https://github.com/Slate-Inside/settings
    git fetch upstream

    # 2. the build tools every repository uses
    sudo apt install build-essential devscripts debhelper git

Each repository's `README.md` lists what else it needs (Qt and KDE
Frameworks for the apps, Python for Slate Update, and so on) and its build
and test commands.

## A change, step by step

Example: you fix a Ukrainian translation in Settings.

    # start from the latest dev, in a branch named after what you do
    git fetch upstream
    git switch -c fix/uk-settings-wording upstream/dev

    # ... edit the files ...

    # build and run the tests (the README says how)
    cmake -S . -B build -G Ninja && cmake --build build
    ctest --test-dir build --output-on-failure

    # say what changed, in the package's changelog
    dch "Ukrainian: clearer wording on the Display page."

    git add -A
    git commit -m "Ukrainian: clearer wording on the Display page"
    git push -u origin fix/uk-settings-wording

Then open GitHub. It offers a **Compare & pull request** button. Check the
line at the top before you click **Create**:

    base repository: Slate-Inside/settings   base: dev   <-   head: <you>/settings   compare: fix/uk-settings-wording

Next time, update first (`git fetch upstream`) and start a new branch from
`upstream/dev`. Don't reuse an old branch for a new change.

A good pull request:

- does one thing: a bug fix, a feature, or a translation, not all three;
- says what it fixes and how you tested it (a screenshot helps for anything visible);
- touches only the files it needs;
- has a short English title, like a sentence.

## Build and test a package

Every repository builds a Debian package:

    dpkg-buildpackage -b -us -uc       # builds and runs the tests; the .deb lands in ..
    sudo apt install ../<package>_<version>_amd64.deb

Try it **in a virtual machine or a test PC**, not on the computer you
depend on. Check what you changed and that the PC still starts, updates
and signs in.

To run the tests of several repositories at once, clone them side by side
with `iso` and run `iso/tools/slate-tests` (`slate-tests list` shows what it
would run).

## The changelog and version numbers

Every change adds an entry to `debian/changelog` (`dch` does it). A
version that was published is never published again with different
contents: Slate Update would not see the change. Maintainers pick the
version number when they publish:

| Pattern | Goes to |
|---|---|
| `1.2~dev1` | Dev only |
| `1.2~beta1`, `1.2~rc1` | Beta and Public Beta |
| `1.2` | Stable |

If you are not sure what to write, add a plain entry and say so in the pull
request: the maintainer fixes the number.

## From your pull request to everyone's PC

    your PR -> review -> merged into dev -> built -> Dev -> Beta -> Public Beta -> Stable

1. **Your tests.** Run the repository's tests before you open the pull
   request, and say in it that they pass. Automatic checks on pull
   requests are coming; until then, the reviewer runs them too.
2. **Review.** A maintainer of the Slate Team reads it, may ask for changes,
   and merges it into `dev`. Answer in the pull request itself, so the
   discussion stays with the code.
3. **Dev.** The package is built and published to the **Dev** channel right
   away, without waiting for a check on our side: Dev users test it and
   report back. That's you too, if you have the `developer` badge.
4. **Beta.** Once Dev's problems are fixed, the build moves up to **Beta**
   (testers with the `beta-tester` badge).
5. **Public Beta.** Then to everyone who picked Public Beta.
6. **Stable.** When the version is ready, it reaches everyone, and `main`
   moves forward.

A fix found in Beta is a new build: it starts again from Dev.

To get the updates yourself: **Settings › Slate Update › Slate Insider**.
Public Beta is open to everyone. Beta and Dev need the badge on your Slate
account (apply at [slateinside.com/en/join](https://slateinside.com/en/join/)),
then sign the PC in under **Settings › Accounts**. More:
[slateinside.com/en/insider](https://slateinside.com/en/insider/).

Only maintainers publish. The publishing tools are public:
[`iso/tools/publishing.md`](https://github.com/Slate-Inside/iso/blob/main/tools/publishing.md)
for the packages, [`bot/publishing`](https://github.com/Slate-Inside/bot/tree/main/publishing)
for the source mirrors.

## Who reviews what

- **Pull requests:** the Slate Team maintainers. Nobody merges their own
  pull request.
- **Publishing to a channel, and releases:** maintainers, with the
  project lead's go for Stable.
- **Applications to the team and the Beta or Dev channels:** the team, from
  the staff panel; you get an answer by mail.

Merged pull requests raise your Trust Score on the team, which opens more
access over time.

## Reporting a bug

Open an issue on the repository of the part that misbehaves (the table
above), or post in `#bugs` on Discord if you don't know which one. Give:

- your channel (Stable, Public Beta, Beta or Dev) and version:
  `cat /etc/os-release`;
- the package version, if you know which one: `apt policy <package>`;
- the steps that make it happen, what you expected, and what happened;
- a screenshot, and the log if there is one: `journalctl -b -p warning`.

One bug per issue. Search first: if it's already reported, add what's new
there. Remove anything private (names, mail addresses, keys) from logs
before you post them.

## The rules

- **Clean-room.** Never copy or port code, configs or patches from CachyOS,
  Bazzite, Nobara or any other distribution. Study the problem and write
  our own fix. The `kernel` repository lists the upstream kernel patch
  series it follows, and says where each comes from.
- **No Snap.** APT first, then Flatpak or AppImage. Never add `snapd`.
- **Changelog on every change**, and never reuse a published version.
- **Tests first.** A fix comes with the test that failed without it. No
  merge on red checks.
- **Stability.** A change must not risk the boot, updates or people's
  files, and never removes packages from a user's PC.
- **No secrets.** No tokens, passwords, keys, personal addresses or IP
  addresses of your network in a commit, a test file, a log or a screenshot.
- **Licence.** Your contribution is published under the repository's
  licence (GPL-3.0-or-later for most of them).
- Be kind. The server [rules](https://slateinside.com/en/rules/) apply on
  GitHub too.
