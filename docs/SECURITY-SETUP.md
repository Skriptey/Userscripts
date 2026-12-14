# Security and update checking — setup guide

Plain-English guide to the automatic security and dependency checks for this
project, and the few switches **only a repository owner can flip by hand**.

## 1. What is already automatic (lives in the repo files)

| What                                                  | Where it runs                                                   | File                                                                       |
| ----------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Weekly update PRs for tools and CI actions            | Private repo, for `main`, `alpha`, `beta`, `release-candidate`  | `.github/dependabot.yml`                                                   |
| Merge those PRs by itself once every check is green   | Private repo (npm updates only; CI-action updates need a human) | `.github/workflows/dependabot-auto-merge.yml`                              |
| Copy a security fix from `main` to the other branches | Private repo                                                    | `.github/workflows/dependabot-security-backport.yml`                       |
| Known-vulnerability check of the tools (`npm audit`)  | Every push/PR on all four branches, plus Mondays on all four    | `.github/workflows/dependency-audit.yml`                                   |
| Leaked-secret scan (`gitleaks`)                       | Every push/PR on all four branches                              | `.github/workflows/secret-scan.yml`                                        |
| Code and style checks, tests                          | Every push/PR on all four branches                              | `.github/workflows/validate.yml`, `lint.yml`                               |
| CodeQL code scanning                                  | **Public mirror only** (needs a paid plan on private repos)     | `.github/workflows/codeql.yml` (triggers on all four branches where exist) |

Things to know:

- **Dependabot has two parts.** _Version updates_ (routine, weekly) are set up in
  `dependabot.yml`, one block per branch. _Security updates_ (a known hole was
  found) are switched on in Settings and GitHub only ever opens them against
  `main`; the backport workflow then copies them to the other three branches.
- Routine updates wait **7 days** after a release before being proposed
  (protects against a freshly poisoned release). Big (major) version jumps are
  not proposed automatically.
- Merges made by the built-in robot account do not start other workflows, so the
  auto-merge workflow starts the site publish by hand after merging into `main`.
- `dependabot.yml` only counts on the default branch (`main`); copies on the
  other branches are ignored by GitHub (harmless).
- The **public mirror only ever receives `main`** (deliberate, see
  `.claude/CLAUDE.md`). So CodeQL on the public repo checks `main` only; the
  free checks above cover `alpha`, `beta` and `release-candidate` in the private
  repo. Publishing those three branches publicly is an open owner decision.

- **Action versions are pinned** to exact commit codes (the readable version
  sits in a comment beside each). Dependabot keeps both up to date. This stops
  a hijacked action tag from running new code in our builds. Same approach as
  Go2My.Link and NetPLAYERapp.
- Design cross-checked against `MWBMPartners/Go2My.Link` (four-branch Dependabot
  plus a push-triggered security backport) and `NetPLAYERapp` (lint and static
  analysis only, no Dependabot). This repo covers everything those do, plus
  `npm audit` and `gitleaks`.

## 2. Manual steps — private repo `Skriptey/Userscripts-dev`

The cloud session this was built in is not allowed to change these settings
(GitHub refused with a "not permitted" message), so please do them once.

1. Open the repo on GitHub → **Settings** → **Advanced Security** (sometimes
   called **Code security**; on the free plan only the free items show).
2. Switch **ON** each of these (all free for private repos):
   1. **Dependency graph**
   2. **Dependabot alerts**
   3. **Dependabot security updates** (opens fix PRs against `main`)
   4. **Grouped security updates** (one PR instead of many), if shown
   5. **Dependabot malware alerts**, if shown
3. **Settings → Actions → General → Workflow permissions**:
   1. choose **Read and write permissions**;
   2. tick **Allow GitHub Actions to create and approve pull requests**;
   3. Save. (Needed by the auto-merge and security-backport workflows.)
4. **Settings → Actions → General → Actions permissions**: leave on "Allow all
   actions" (or allow GitHub-owned plus the ones in use), so Dependabot can
   bump action versions.
5. **Settings → General → Pull Requests**: tick **Automatically delete head
   branches** (keeps Dependabot branches tidy).
6. Labels: confirm labels `dependencies`, `javascript`, `github_actions` and
   `security` exist (Issues → Labels → New label). Dependabot creates the
   first three itself; `security` is added by GitHub on security PRs. The
   backport workflow depends on that `security` label.
7. Not available on the free private plan (don't hunt for them): CodeQL / code
   scanning, secret scanning with push protection, dependency review, private
   vulnerability reporting, rulesets / branch protection. The workflows above
   replace what they can (npm audit, gitleaks).

## 3. Manual steps — public mirror `Skriptey/Userscripts`

Public repos get the extra tools free. Ask an owner to do:

1. **Settings → Advanced Security** (or **Code security**) → switch ON:
   **Dependency graph**, **Dependabot alerts**, **Dependabot security
   updates**, **Private vulnerability reporting**, **Secret scanning** and
   **Push protection**.
2. **Code scanning**: nothing to enable by hand — `codeql.yml` is mirrored and
   runs by itself. Check **Security → Code scanning** after the first run. (If
   you prefer GitHub's "default setup" instead, delete `codeql.yml` first —
   running both causes an error.)
3. **Settings → Rules → Rulesets → New branch ruleset** for `main`: require a
   pull request, and require the status checks "Lint & validate", "npm audit"
   and "gitleaks (CLI)" to pass. (Rulesets work on public repos on the free
   plan.) Remember `publish.yml` pushes to this repo as an App — add the App as
   a bypass actor or the mirror will be blocked.
4. **Settings → Pages**: confirm Source = GitHub Actions (already in use).

## 4. How to check it all works

1. **Insights → Dependency graph → Dependabot** (private repo): each of the 8
   entries (npm + actions × 4 branches) shows a recent check; click
   **Check for updates** to run now. A config error appears here.
2. After the first Monday, expect PRs against each branch; npm ones merge
   themselves when green, action ones wait for you.
3. **Security → Dependabot** shows alerts; a fix PR appears against `main`
   within minutes, and a `backport/<branch>/pr-N` PR for each other branch
   after it merges.
4. **Actions** tab: "Dependency audit", "Secret scan" and "Lint & validate"
   should show runs for `alpha`, `beta` and `release-candidate` after any push.

## 5. If something fails

- _Auto-merge says "checks still running"_: re-run it from the Actions tab.
- _Backport PR didn't run its checks_: close and reopen it (PRs opened by the
  built-in account don't start workflows on their own).
- _Backport conflict_: an issue "Manual backport needed" is opened; apply the
  fix by hand.
- _Branches drifted apart_ (each channel gets its own bump commits): realign
  with `git push --force-with-lease origin main:<branch>` once only bot
  commits differ, or merge `main` into the branch.
