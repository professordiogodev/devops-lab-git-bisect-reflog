<p align="center"><img src="assets/banner.svg" alt="Git: Who Broke the Build?" width="100%"></p>

| | |
|-|-|
| **Time** | 60 min |
| **Cost** | free |
| **You need** | Git in your Ubuntu environment |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=88a9e170" width="300" alt="Eight commits in a row: git bisect tests the middle one, halves the range three times and lands on the first bad commit"></p>

```text
MISSION BRIEFING - Operation Green Build
Festival day : 40 food trucks print a Clippy QR code on their menu boards
Status       : the nightly tests are RED
Squad        : you, one release manager, two developers
Levels       : 3          Time limit : 60 minutes             Lives : unlimited (git remembers)
```

The nightly run was green last week. Since then, 40 commits landed from three people. The release manager's order: *"Find the commit that broke it. I am not reading 40 diffs."*

While you work, a developer calls in panic: *"I ran the wrong command and my premium-tier branch is empty. Three days of work!"* And before the festival opens, one small fix from `develop` must reach `release/1.0`, **without** the unfinished work next to it.

Three levels, one repository. Each level has a boss question at the end.

> [!IMPORTANT]
> **Your mission**
> - **Level 1:** find the guilty commit automatically with `git bisect`
> - **Level 2:** rescue three "lost" commits using the reflog
> - **Level 3:** move exactly one fix to the release branch with `git cherry-pick`

**Time:** 60 min | **Cost:** free | **You need:** Git and Python 3 in your Ubuntu environment

> [!NOTE]
> **New to these Git tools?** Each level gives you the commands, what Git prints and what it means. Your hashes (the codes like `0ba4732`) will differ from the examples; use your own.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: four words

| Word | What it means |
|------|---------------|
| **hash** | the unique name of a commit, like `0ba4732`. Git shows the first 7 characters; that is enough |
| **HEAD** | "where you are now". `HEAD~39` means "39 commits before where I am" |
| **detached HEAD** | you are looking at an old commit directly, not at a branch. Fine for looking; `git switch main` brings you back |
| **exit code** | every program ends with a number: `0` means success, anything else means failure. `echo $?` prints the last one |

**Bisect** finds the commit that broke something by cutting the history in half again and again, like guessing a number between 1 and 40 with "higher or lower":

```text
good ●──●──●──●──●──●──●──●──●──●──●──●──●──●──● bad
                        ↑ test here: good or bad?   then only half is left
```

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level 0 - Boot the game

Fork this repository, clone your fork, go into its folder and run the setup:

```bash
cd devops-lab-git-bisect-reflog
./setup.sh
```

It ends with:

```text
Ready: /home/you/devops-lab-git-bisect-reflog/sandbox/clippy
commits on main: 40
```

You get `sandbox/clippy` with 40 commits on `main`, a `develop` branch and a `release/1.0` branch. Go there; work in `sandbox/clippy` unless a level says "lab repo":

```bash
cd sandbox/clippy
```

Before you start, look around:

1. Run the project's test: `./test.sh`. It ends with:

```text
AssertionError: short codes must be 6 characters, got 7
```

Something made the short codes one character too long.

2. `git log --oneline` shows the 40 commits, newest first. Skim the messages and **write your guess** for the guilty one. It is fine to be wrong, and it makes the next level funnier.
3. The first commit ("Clippy baseline with tests") was green. Confirm it, then come back:

```bash
git switch --detach HEAD~39
./test.sh
git switch main
```

The middle line prints `all tests passed`.

> [!NOTE]
> **Predict** If you tested commits one by one from newest to oldest you might need up to 39 runs. If you cut the history in half each time, how many runs do 40 commits need at most? Write a number. It is your bet for Level 1.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level 1 - Bisect: let Git search

<p align="center"><img src="assets/gifs/recon.gif?v=f9b5f65c" width="640" alt="A real terminal recording: git bisect run tests commits automatically and prints the first bad commit"></p>

**Play it by hand first.** Tell Git where the search starts and ends:

```bash
git bisect start
git bisect bad                    # the commit you are on now is broken
git bisect good HEAD~39           # the baseline was fine
```

Git jumps to a commit in the middle and prints it, for example `[13554e5...] Add metrics endpoint`. Now repeat:

1. `./test.sh`
2. If it says `all tests passed`, type `git bisect good`. If it shows the `AssertionError`, type `git bisect bad`.

Each answer halves the search. When Git prints `... is the first bad commit`, it has found it. Count the steps and compare them with your bet. Then leave the search:

```bash
git bisect reset
```

**Now the speed run, fully automatic.** `git bisect run` runs the test itself at every step and reads its exit code (0 = good, anything else = bad):

```bash
git bisect start HEAD HEAD~39
git bisect run ./test.sh
```

It ends with:

```text
0ba4732b13b3cd7f6ae8904b1d7830b6ff78992b is the first bad commit
commit 0ba4732b13b3cd7f6ae8904b1d7830b6ff78992b
Author: Tomas Costa <x@clippy.dev>
```

**Save your score.** Write the **short hash** of the guilty commit (the first 7 characters, from your own output) into `culprit.txt` in the **lab repo** folder, two levels up (`../..`), then end the bisect:

```bash
git bisect log
echo 0ba4732 > ../../culprit.txt
git bisect reset
```

`git bisect log` prints the whole search, step by step: copy it now, your submission needs it (after `reset` it is gone).

> [!NOTE]
> **Think** *Boss question.* Look at the guilty commit with `git show 0ba4732` (your hash). Its message says "readability". What does that tell you about trusting commit messages, and what would have caught the bug before it reached `main`?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level 2 - Rescue: the work that "vanished"

Go to the **lab repo** and run the accident:

```bash
cd ../..
./oops.sh
cd sandbox/clippy
```

It creates a branch `premium` with three commits, then runs `git reset --hard main` on it. Look: `git log --oneline premium` shows only `main`'s commits. The work is "gone".

**1. The reflog** remembers everywhere `HEAD` has been, even after a reset:

```bash
git reflog | head -6
```

```text
c8aff25 HEAD@{0}: checkout: moving from premium to main
c8aff25 HEAD@{1}: reset: moving to main
efed003 HEAD@{2}: commit: Add premium tier: invoices
a99ff30 HEAD@{3}: commit: Add premium tier: limits
8ccf4b5 HEAD@{4}: commit: Add premium tier: plans
```

Read it from the bottom up: three commits, then the reset. The last commit before the reset (`Add premium tier: invoices`, `efed003` here) still exists. Try also `git reflog show premium`.

**2. Rescue it** with a new branch that points at that commit:

```bash
git switch -c rescued efed003
```

**3. Check** that the three "Add premium tier" commits are on `rescued`: `git log --oneline rescued | head -4`. Then `git switch main`.

> [!WARNING]
> **Break it** *Boss question.* Git eventually deletes unreachable commits (`git gc`). Look up how long the reflog keeps entries by default (`git help gc`, search "gc.reflogExpire"). What does that tell you about how fast you must react?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level 3 - Cherry-pick: one fix, nothing else

On `develop` the whitespace fix sits between two "WIP: ... do not release" commits. A merge of `develop` would ship the unfinished work to forty food trucks.

**1. Find the fix:**

```bash
git log --oneline develop | head -3
```

```text
c98de41 WIP: invoices, do not release
be15414 fix: strip whitespace from submitted urls
83dcb41 WIP: premium tier, do not release
```

**2. Copy only that commit** onto the release branch. `cherry-pick` copies one commit; `-x` adds a line to the message saying where it came from:

```bash
git switch release/1.0
git cherry-pick -x be15414
```

It prints `[release/1.0 d0a7a37] fix: strip whitespace from submitted urls`.

**3. Compare the hashes** of the original (`be15414`) and the copy (`d0a7a37` here). Why are they different? (Hint: what else does a commit record besides the change itself?) Look at the end of the copy's message: `git log -1`.

Go back with `git switch main`.

> [!NOTE]
> **Think** *Boss question.* A half-finished edit is sitting in your working tree when the request arrives (imagine one). Which command parks it safely so you can switch branches, and which brings it back?

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `You are in 'detached HEAD' state` | normal during bisect and after `--detach` | `git switch main` (after `git bisect reset` if a bisect runs) |
> | `./test.sh: No such file or directory` | you are in the lab repo, not the sandbox | `cd sandbox/clippy` |
> | `./oops.sh: No such file or directory` | you are in the sandbox | `cd ../..` |
> | `fatal: a branch named 'rescued' already exists` | you made it before | `git branch -D rescued` and create it again from the right hash |
> | `error: could not apply ...` during cherry-pick | the commit does not fit | `git cherry-pick --abort` and check you are on `release/1.0` |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Final boss - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=b62dc5b2" width="300" alt="A terminal running verify.sh and printing PASS lines"></p>

From the **lab repo** folder:

```bash
./verify.sh
```

Each line starts with `PASS` or `FAIL`, grouped by level. All checks green means the festival opens on time.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **Skip a commit.** Run bisect again and use `git bisect skip` when a commit cannot be tested.
- **blame.** On the guilty file run `git blame shorten.py`. Compare with what bisect told you.
- **Revert.** Fix the bug on a new branch with `git revert <guilty-commit>` instead of editing the file. When is revert better than a manual fix?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=45a22298" width="300" alt="A terminal running verify-teardown.sh and printing TEARDOWN VERIFIED"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the `sandbox/` repository (your `culprit.txt` stays).

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `culprit.txt`: the short hash of the commit that broke the tests

**Questions to answer**

1. Paste your `git bisect` session log (`git bisect log`). How many steps did it take for 40 commits, and why is that number so small?
2. Which commit broke the tests, and what did it change? Why did the tests of the commits *before* it still pass?
3. You lost three commits with `git reset --hard`. Paste the `git reflog` lines that let you find them. How long does Git keep that safety net?
4. What is the difference between `git cherry-pick` and `git merge`? Why did the cherry-picked commit get a new hash?
5. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
6. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
