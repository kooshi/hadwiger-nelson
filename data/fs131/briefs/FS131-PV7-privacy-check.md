# Brief FS131-PV7 — the privacy check before a push: every unpushed commit, every file version and message it would publish

*Written 2026-11-29 13:45 UTC by Keryx, the coordinator (the top-level session). Launch line: "Your brief is on disk: read it in full first."*

brief: FS131-PV7
  identity: the Clerk — your agent file (`.claude/agents/clerk.md`) is your identity and your workflow; here you run a mechanical check and report what it finds, deciding nothing
  role: the privacy check the standing protocol requires before every push to the public repository — the publication guard over everything the push would publish, with the identities and sizes beside it
  launch: now, in a worktree with no Lean build, on a branch at the last commit to be pushed; no other agent is running
  mission: § Why this job
  statements: § Why this job
  acceptance: § Done means
  yours: § What is yours to decide
  fences: none — nothing here is blind to you
  channel: message the coordinator ("main") by SendMessage at once if the guard refuses anything or a check cannot run; the report goes to `data/fs131/reports/FS131-PV7.md` and to "main" as your hand-back
  standing rules: plans/STANDING-RULES.md — part of this brief; read it in full (never push; everything committed may be published)
  record: `data/fs131/reports/FS131-PV7.md` (new)
  touches: in the worktree `/home/kooshi/source/lean-dir/.claude/worktrees/filing2` (branch `fs131-pv7`, at the commit that adds this brief; no Lean build): your script under `data/fs131/pv7/` (start from the last check's script, `data/fs131/pv6/check.py`, copied there) and `data/fs131/reports/FS131-PV7.md`; the guard's raw output only in the scratch folder your launch message names, never in the repository. Commit on your branch by explicit path; the coordinator merges it; never push
  budget: about 80k by the harness's count, as guidance; save a stage after the script runs; hand back before about 150k

Hello. The repository is public, and the owner has reviewed one new commit and asked for it to be pushed. The standing
protocol ships unpushed commits once a clerk has checked them. A commit hook already runs the guard on every commit; your
check is the one that covers everything at once, including what the hook skips (binary files, files over 10 MB). The range
is small: the four commits the last check left for the next push (its own brief, script, report and inventory line), one
commit adding a record of outside work that cites this project (`CITED-BY.md`, with one-line edits to `CLAUDE.md`,
`BIBLIOGRAPHY.md` and `README.md`), and the commit that adds this brief. `CITED-BY.md` names two outside authors as they
sign publicly (a GitHub handle, and one author's own published name); the guard decides whether anything in it is on the
private lists.

## Why this job

> W8: (2026-10-16, answering the four open decisions of the day's reports) 1. use a clerk for the privacy check, then if clean you can push
> — source: data/fs131/REQUEST-2026-10-13.md

The rule every committed file already follows:

> 13. **Everything you commit may be published.** Write nothing personal into a tracked file, a commit message or a report: no
> — source: plans/STANDING-RULES.md

## What is checked

The range is every commit in `5049e2fbd..fs131-pv7` (`5049e2fbd` is `origin/main` as fetched at this brief's writing, and
`fs131-pv7` is your branch as created, before your own commits). A push publishes every one of them, so an intermediate
version of a file counts as much as the last.

1. **Every file version:** for each commit in the range, every file it adds or modifies, at that commit's version
   (`git show <commit>:<path>`), written under the scratch folder and passed to the guard. A file that is not text goes on a
   separate list (path, commit, size, type) and is not passed.
2. **Every commit message,** in full, passed to the guard.
3. **Identities:** every distinct author and committer name and e-mail address in the range, counted.
4. **Sizes:** every file version above 10 MB, with its size (GitHub refuses a file above 100 MB).
4b. **Compressed files** (gzip): decompress each version under the scratch folder and pass the text to the guard; a match
   in the compressed bytes themselves is noise, so report the decompressed result.
5. **Names:** every path in the range whose name looks like a credential or a transcript (the names ".env", "auth.json",
   "*.pem", "id_*", "*.key", "*.jsonl", or anything under a folder named "chats-bak") — listed by path only. **Never open such a file**, not even to
   pass it to the guard: say it is there and stop. **One exception:** a `*.jsonl` file under a job's own
   `data/fs131/<job>/` folder, written by this project's tools (a query log), is not a transcript: list it, and pass every
   version of it to the guard like any text file.

The guard's command is in your launch message; it reads private lists that are never written into the repository.

## Done means

1. **The script** (`data/fs131/pv7/check.py`, from the last check's `data/fs131/pv6/check.py`, with its planted refusal and
   planted name match run first as its controls, each seen to fire): it takes the range, the scratch folder and the guard's
   command as arguments (it names neither the folder nor the command itself), walks the range, runs 1–5, and prints a
   summary of counts. Run it; save a stage.
2. **The report**, in the standing rules' form: the range and its commit count; file versions checked, non-text files
   listed, messages checked; the guard's refusal count; the identities with their counts; the large files; the name
   matches. **For any refusal, give only the commit, the path and the line number — never the matched text**, because
   the report is committed and may be published. End with one line: `CLEAN` if the guard refused nothing, no name
   matched and every identity is the one noreply address, or `NOT CLEAN` with the reason.

## What is yours to decide

How the script walks the range and batches the guard's calls. Nothing else: if a check cannot run as written, say so and
stop rather than substitute another.
