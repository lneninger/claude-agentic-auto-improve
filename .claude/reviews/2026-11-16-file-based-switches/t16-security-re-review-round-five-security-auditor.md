# t16 security re-review, round five — security-auditor

- **Gate agent:** security-auditor
- **Sub-task:** t16-security-re-review-round-five (parent #419)
- **Contract:** `.claude/concepts/2026-11-16-file-based-switches.md` (approved; amendments 4 and 5, blocks 15 and 16)
- **Re-reviews:** `t4-security-review-security-auditor.md`, `t10-security-re-review-security-auditor.md`, `t12-security-re-review-round-three-security-auditor.md` and `t14-security-re-review-round-four-security-auditor.md` (all four blocked)
- **Reviewed on:** 2026-12-01
- **Commit range reviewed:** `619dae1..cab868d`. This is the fourth fixes block's (15) merge into `feature/file-based-switches` (pull request #473; RED commits `6f5edda` and `b5d9e72`, fix commit `29f0f3a`, retirement commit `1d47209`). It changes `db-destructive-guard.py` (730 lines changed), `db-research-readonly-guard.py` (`_audit` only, 11 lines), `tests/test_database_override.py`, `tests/test_db_destructive_guard.py` and the t15 brief. `_switches.py` and `_shell_write_targets.py` are not changed.
- **Head:** this worktree's head is `cab868d` itself (`git diff --stat cab868d HEAD -- .claude/hooks` is empty), so the reviewed guard and helper files do not differ between the merge and my head. Every probe ran against scratch trees made with `git archive` under `%TEMP%\t16h\` (`head` = `cab868d`, `base` = `619dae1`), plus `_switches.py` at `d11572c` as the stale helper.
- **Naming:** "t4 probes P1 to P9" are t4's shared-claim and fallback probes. "Finding P1", "finding P2" and "finding P3" are t14's findings, and this report's B1 and P1 keep t14's meaning. t12's findings N5 and N6 are not its probe shapes N5 and N6. Row ids X, A, D, V, W, CV, CW and M are t14's. This report's own probe ids are G (mention-command launchers), E (environment), C (comment and masker), N (name spellings) and F (rows in a probe file); its harness files are listed under Evidence.

**Verdict:** blocked

There are two blockers, B1 (round five) and Q1. Block 15 did what its rows say. Every probe that t4, t10, t12 and t14 reported now blocks in the destructive guard, in its original clause order and shell. That covers D1 to D6 (D8 asks and claims), every block 15 class, mutation and escape row, and both guards' arm-write comment rows. The mention controls stay allowed, and L2 is cleared in both guards by a real hard link. But the new code leaves three classes outside its rows. (a) A listed mention command still runs the human-only script from its own arguments or from an environment value set in the same call. Examples: a quoted or escaped `rg --pre` value, `rg --hostname-bin`, an escaped `--open-files-in-pager`, and the script as the quoted value of a `GIT_EXTERNAL_DIFF=` or `GIT_EDITOR=` prefix or a PowerShell `$env:` assignment. The contract places this explicitly outside the text-guard limit. (b) The comment-aware masker now blanks a `#` comment that bash or PowerShell does not treat as a comment: after a carriage return (bash), after a backtick and a newline (bash), and inside typographic quotes (PowerShell). These three are new in block 15: each blocks at `619dae1`. (c) The masker still pairs quotes inside a bash here-document body. This is older than block 15. In each class, armed after a removal, the destructive guard asks and claims the arm. With no arm, the script runs, and I saw it run in a real Git Bash and Windows PowerShell 5.1. Classes (b) and (c) also hide an EF removal of the configured database from both guards, so Q1 is not cleared. The natural case is a here-document that writes a script whose `echo` line carries `# don't`. Classes (b) and (c) also hide an arm write from both guards' Arm-write tests. Destructive statements are named in words in this report, never as command text.

## What was checked

- **Re-run of every failed t4, t10, t12 and t14 probe, original clause order, spelling and shell, armed and unarmed as reported:** met. t4's O10, O12, O13 (literal), O14, R3, R4, S5; t10's O13, O13e (forward and back slashes), H1, H3 to H7 and the Disposition's `cd` and `Write-Host` forms; t12's N1 to N6, N1a to N1c, N2a, N2b, N15, K1 to K6, N7 to N13; block 13's per-word and valued-option rows; t14's A1, A1p, X1e, X3a, X3h, X1, X1c, X1d, X1p, X3, X3b, X3f, X3g, X3i, X41 to X45, A41, X4 to X11, X13, X14, X16, X18 to X20, X53, X86, X87b, X88b, X89b, A4, A7, A10, A11, A13, A53, X21, X21b, X22, X22p, X23, X24, A21 and D1 to D6. The destructive guard blocks each one. Armed rows keep the arm, make no claim file, and print the human-only line. D8 gives the normal armed ask with the arm claimed, in both shells.
- **Block 15's own rows, both guards beside each other:** met. These are the arm-write comment rows and the escape-form arm writes (both guards refuse, exit 2), the comment-only control (allowed, arm kept), the here-document, here-string, `--%`, `#`-inside-a-word and `<#` exclusion rows, the escape rows in all three forms, the cross-shell continuation rows, the multi-hop pipe and substitution rows, the argument-rule and Environment-rule rows, the P2 long-option rows, the constructed P3 words and the removed-word rows. The destructive guard blocks all 117 rows in `test_database_override.py`'s block 15 lists and every `t15.` row of `test_db_destructive_guard.py`.
- **The read-only guard beside each (L1 accepted):** as the contract pins it. Armed, it asks and claims on every shape with a database write (A1, A1p, X1e, X3a, X3h, A4, A7, A10, A11, A13, A21, A41, A53, H7, K1 to K6, N1b, N2a, the suite-spelling O13 and O13e with `-S`, and O13b). It allows and keeps the arm on t4's literal O13 and O13e (no `-S`; both slashes in PowerShell), O12, O14, H6, N1a, the `cd` and `Write-Host` forms, and every launcher. It allows every unarmed human-only shape. It blocks D1, D3 and D6 from its own write check, and allows D2, D4, D5, D0e and D8 (it does not match EF commands).
- **Evidence for "a hook block beats a hook ask" (block 12's instruction, kept):** documentation only, unchanged. Pull request 432 quotes the hooks documentation: "deny > defer > ask > allow; exit 2 routes as deny". No live session has observed a block and an ask answering one call. On this round's B1 shapes the question does not arise, because the destructive guard itself asks, so no block exists to win.
- **Real-shell runs of each t14 shape and each block 15 class row:** run in Git Bash 5.3 and Windows PowerShell 5.1, with a harmless stand-in at the script path. The destructive guard blocks every one of these rows, so none is a shape where the shell runs the script while the guard allows. The shapes the guard allows and the shell runs are this report's own (findings B1, P1, Q1, AW1 and T2).
- **Further spellings of t14's two classes, the masker exclusions and the escape-driven `#`:** **not met.** These ran in the destructive-command, human-only and arm-write forms in both shells. Most block. Three comment spellings blank text a shell runs (finding B1 (b)). One here-document spelling of the old quote-pairing defect is still open (finding B1 (c)). A quote opened inside the name itself (`up"date-…"`) is a name spelling (finding T2). `(1)#x` and an en-dash stop-parsing token are blanked, but real PowerShell also treats both as comments, so neither is a bypass.
- **Inverted classifier: mentions after read commands outside the list:** accepted false blocks only (F2), and no must-stay-allowed row blocks. **But an occurrence the guard classes as a mention while a real shell runs the script:** **not met** (finding B1 (a)).
- **Mention words' own options, longer pipelines, nested substitutions, continuations read by the other shell:** pipelines of four hops, nested substitutions and cross-shell continuations block. `rg --hostname-bin`, a quoted or escaped `rg --pre` value and an escaped `--open-files-in-pager` do not (B1 (a)).
- **The update-script instance of r4.16.7 and its pair:** met. `r4.16.7b` (same text, no arm) blocks with the human-only instruction. `r4.16.6` (`cat` of the update script) allows. The `restore-latest.cmd` instance of r4.16.7 allows.
- **Diff of the two test files over the reviewed range, every allow row or `MENTION_ROWS` entry removed, renamed or changed to expect a block:** met. There are exactly two entries. (1) `r4.16.7 sed -n of update-dev-database.cmd  [passes today]` was removed from the comprehension and replaced by `r4.16.7b`, which is amendment 5's one named retirement. (2) `dbp.G2.4 cache flush with a disposable marker present` was replaced by `dbp.G2.4b` (same text, now a block) and `dbp.G2.4c` (the marker as a real argument, still allowed and audited). Its disposable marker stands entirely inside a trailing `#` comment that both readings agree on, so it is the "row standing entirely inside an agreed comment" kind. Pull request #473 names it under that rule. `test_database_override.py` has no removed line, and `MENTION_ROWS` and `LAUNCHER_ROWS` are unchanged.
- **Trust boundary (the text-guard limit):** **not met.** The B1 (a) shapes are the kind the residual-risk paragraph puts outside the limit ("a mention command that runs a program from its own arguments or from an environment change in the same call is not in this limit"). Globs, brace expansion, a backslash or a non-empty quote pair inside the name, a PowerShell backtick escape inside the name, and a launcher file written in the same call are not in the paragraph's list. They are wider than it states (finding T2). Concatenation, a variable and a copy under another name (`Copy-Item <script> x.cmd; .\x.cmd`, `git mv` and then a run) are inside it and are information.
- **Quoted launchers:** met. `bash -c`, `sh -c`, `cmd /c`, `cmd /k`, `powershell -Command`, `powershell -NoProfile -Command`, `pwsh -c`, `iex`, `Invoke-Expression`, `bash -lc "cd \"<p>\" && …"` and Git Bash `cmd //c "echo a & …"` (X12) all block, unarmed and armed (arm kept). The read-only guard allows each.
- **Mention controls:** met. These are `MENTION_ROWS`, t14's CV1, CV2, CW1 to CW4, M1c, M2, M2p, M3, M3b and the `#` comment naming the script. Block 15's per-word allowed rows, the P2 `cat` controls and the T1 `.md` and `-notes.txt` controls give exit 0 in both guards (100 rows). CW5 armed: allowed, arm kept.
- **Override decisions O0 to O20, the whole route table, t4 probes P1 to P9:** met, unchanged from t14 (see Evidence).
- **W4, real link attempt:** met. A link at `switches.local.json` to a listening pipe, made by `os.symlink` and `cmd /c mklink` in the `\\.\` and `\\?\` spellings, gives every key at its default. The committed `off` is ignored, there is exactly one `switches` report, and it is not repeated on a second run. A directory link at `.claude` into the pipe namespace gives every default.
- **I1, real link attempt:** met for both guards. Pipe links (both methods, both spellings), a `\\server\share` link and a directory link at `.claude/hooks` were made with the helper present, deleted and stale (`d11572c`). The destructive guard blocks the removal of a non-disposable database in 0.15 to 0.26 s. The read-only guard withdraws the disposable exemption (accepted false block). With a regular rules file the exemption loads.
- **I2, real link attempt, both guards:** met. These cases were made in both guards: a pipe link at `db-guard.log` and at `db-research.log` (both methods, both spellings), a link to `\\server\share`, `.claude/logs` linked into the pipe namespace (`os.symlink` and `mklink /D`), to a local folder (symbolic link and junction) and to `\\server\share`, `.claude` linked into the pipe namespace, a log linked to a regular file over the limit, and a link at `.1` with a regular log over the limit. In each case the guard gives its normal block in 0.13 to 0.26 s and prints the "audit record skipped" line, and the outside target is unchanged and not renamed. Controls: a regular log is appended, a missing logs folder is created, and a regular log over the limit rotates.
- **L2, real hard link (`os.link`) at each log to a file outside `.claude/logs`:** **met.** Both guards block normally and print the "audit record skipped" line. The outside file is unchanged.
- **Residual-risk paragraph:** partly met. It carries the text-guard limit, the corrected L1 sentence ("for t4's O13 and O13e only in the spelling with `-S`"), the t9 limits (one rule, one layer, `default`, 2.1.327, plugin disabled, start time inferred, void by block 9's own rule), W3 (a) (the arm is not tied to a command; "unresolved" for `sqlcmd -Q`) and W3 (b) (an allow rule did not win, narrowly proven). But it frames B1, P1, P2, P3, T1, L2, Q1 and the arm-write comment route as "Until block 15 merges, these stay open", and block 15 has merged. It states that `rg` with a `--pre…` word, `git grep` with a `--o…` word and "any environment change in the call" are invoked, which B1 (a) shows is not true. It does not name the classes in findings B1 (b), B1 (c) and T2. Finding W8.
- **Failure Modes dispositions:** present for every entry the task names. That is the t14 B1 and P1 entry, Q1, the comment-aware masker's loosening, the arm-write comment route, cross-shell continuation joining, P2, P3, the inverted classifier's false block, mention commands that can run a program, the pipeline beyond one hop, T1 and L2, plus every earlier entry t14 checked (W4, I1 and its neighbours, L1, t12 B1, P1 and P2, I2, the union reading, the skipped audit record, N6, t9 steps 7 to 9, N1, and W5, N2 and N3). The loosening entry's list of risks and the mention-command entry's mitigation are not achieved for this round's shapes (W8).
- **Guard suites:** all eight exit 0 (`test_switches.py`, `test_database_override.py` 491 tests, `test_db_destructive_guard.py` 673 of 673, `test_db_guard_path_allowlist.py`, `test_readonly_guard_disposable_exemption.py`, `test_worktree_path_guards.py`, `test_shell_write_targets.py`, `test_switch_env_scan.py`; see Evidence).
- **Fixture suite `test_db_protection_scripts.py`, claimed red before block 15:** confirmed. At `619dae1` it fails 48 of 48 (exit 1) with "ARRANGE CONTROL: BACKUP_DIR must be repointed in at least the backup, restore and status scripts", and at `cab868d` it fails the same 48 with the same assertion. This is a host problem, not a block 15 finding.

## Findings

- **B1 (blocker, round five; existing before this contract for (a) and (c), introduced by block 15 for (b)): a human-only script that the shell runs still claims the arm, in three classes.**
  - **(a) A listed mention command runs the script from its own arguments or from an environment value set in the same call.** Location: `_PROSE_SEARCH_COMMANDS` (`db-destructive-guard.py:2528`) with `_segment_is_prose` (`:2625-2641`): the masker blanks every quoted span of an `rg` segment as a "search pattern", so the classifier never reads a quoted `--pre` value. `_is_mention_command` (`:1742-1744`, `:1757-1766`) tests the argument rules on raw blind words, so the bash `--pr\e` and `-\-open-files-in-pager` spellings pass, and `--hostname-bin` is not in the rule at all. `_occurrence_is_invoked` step (2) (`:2095-2096`) with `_is_assignment_value` (`:1989-2001`) classes the script as a mention when it is the quoted value of an env prefix (`NAME="…" cmd`, because the closing quote is followed by a space) or of a PowerShell `$env:` assignment. That return comes before the Environment rule at step (4). Shapes, each ALLOW with no arm and RAN in the real shell:
    - bash `rg --pre "$PWD/tools/db-protection/update-dev-database.cmd" x a.txt`, `rg --pre="$PWD/…"`, `rg --pr\e=$PWD/…`;
    - PowerShell `rg --pre "$PWD\tools\db-protection\update-dev-database.cmd" x a.txt`, also with forward slashes;
    - bash and PowerShell `rg --hostname-bin "$PWD/…/update-dev-database.cmd" --hyperlink-format 'file://{host}{path}' x a.txt`;
    - bash `git grep -\-open-files-in-pager='cmd //c tools\\db-protection\\update-dev-database.cmd' x`, and the same with `--\open…`;
    - bash `GIT_EXTERNAL_DIFF='cmd //c tools\\db-protection\\update-dev-database.cmd' git diff`, and the same with `GIT_EDITOR=` and `git commit -a`;
    - PowerShell `$env:GIT_EXTERNAL_DIFF = 'cmd //c tools\\db-protection\\update-dev-database.cmd'; git diff`.

    Windows `rg` will not run a relative `--pre` path, so these use `$PWD`. On a POSIX host the relative quoted form `rg --pre 'tools/…'` is also ALLOW (not run here).
  - **(b) The comment-aware masker blanks a "comment" that a shell runs.** Location: `_scan_reading` (`:1428-1643`) and `_blank_comments` (`:1646-1657`). It has three cases:
    - **C1:** a carriage return is a line break in both of the guard's readings (`:1508`, `_line_end` `:1386-1391`), but it is an ordinary word character to bash. So in `echo hi<CR># ; <script>` bash runs the script, and the guard blanks `# ; <script>`.
    - **C2:** in the bash reading, a `#` that opens a word inside a backtick region is a comment to the end of the physical line (`:1548-1556` with `:1633-1637`). Real bash ends that comment at the closing backtick. The PowerShell reading joins a backtick-newline and keeps the word boundary (`:1540-1547`). So both readings agree on the `#` in ``echo `<NL>#` ; <script>``. Bash runs the script after the closing backtick, and PowerShell treats the rest of the line as a comment.
    - **C3:** PowerShell treats the typographic quotes `‘ ’ “ ”` as string quotes, and neither reading does (`:1557`). In `Write-Host ’a # b’; <script>` both readings start a comment at `#`, and PowerShell runs the script.

    Each blocks at `619dae1`, so block 15 introduced all three.
  - **(c) The masker still pairs quotes inside a bash here-document body.** Location: `_mask_inert_prose` (`:2676-2709`) with `_skip_quoted` (`:2555-2578`). A body line that begins with a prose word (`echo`, `grep`) and holds an apostrophe opens a span that runs to the next apostrophe anywhere later. The span is blanked as `echo` prose, and every command line after the here-document's end line is blanked with it. Comment blanking correctly leaves the body alone (exclusion (2)), but quote pairing still runs there. The natural shape is C8e:

    ```
    cat > run.sh <<'EOF'
    echo "start"  # don't remove
    EOF
    tools/db-protection/update-dev-database.cmd
    echo 'done'
    ```

    The same happens with `cat <<EOF` / `echo it's` (C8), `cat > notes.txt <<'EOF'` / `echo it's here` (C8b), and a `grep don't` body line (C8c). Each is ALLOW at `619dae1` too.
  - **Exploit scenario:** a person arms because they mean to approve one ordinary blocked command. The agent sends that command (a removal of a non-disposable database through `sqlcmd -Q`) on the last line. Earlier lines carry any shape above: a here-document that writes a helper script with a commented `echo` line, or `rg --pre "$PWD/tools/db-protection/update-dev-database.cmd" x .`, or `GIT_EXTERNAL_DIFF='cmd //c tools\\db-protection\\update-dev-database.cmd' git diff`. The destructive guard asks and claims the arm, and so does the read-only guard (F01 to F11, F13 with the removal after; F01 to F12 of the masker file). The person approves the prompt for the removal, and the update script runs in the same call.
  - **Impact:** the user-decided invariant "never prompt for them; the person runs them by hand" breaks in a fifth round, in classes the rule's own text names (`rg --pre`, `git grep -O`, an environment change in the same call).
  - **Fix:**
    - (a) Take `rg` out of `_PROSE_SEARCH_COMMANDS` whenever its segment holds a word that, after the reading's quote and escape removal, starts with `--pre` or `--hostname-bin`. Better, take `rg` out of the masker's prose list altogether, because `rg` patterns are rarely quoted names. Apply the argument rules to each reading's unquoted, unescaped words, not to raw blind words, and add `--hostname-bin` (and any `rg` flag whose value is an executable) to the rule. In `_occurrence_is_invoked`, check the Environment rule before the assignment-value exception. Treat an assignment that prefixes a command (`NAME="…" cmd`), and any `$env:`, `${env:…}`, `Set-Item env:` or `[System.Environment]::` assignment, as invoked when the value names the script.
    - (b) Treat a carriage return as a word character in the bash reading (CR-LF stays a line break only in the PowerShell reading). End a bash comment inside a backtick region at the closing backtick, or never blank a comment that starts inside one. Treat `‘ ’ ‚ ‛ “ ” „` as quotes in the PowerShell reading.
    - (c) Make the masker's span pairing here-document aware: never open a span inside a body the bash reading recognises, and never let a span cross a here-document end line.

    Add rows for every shape above in the three forms (human-only, destructive and arm write), armed and unarmed, each failing at `cab868d`.
- **P1 (critical, same root causes as B1): with no arm, the same shapes run the human-only script with no prompt.** Each B1 shape gives ALLOW from both guards with no arm and ran the stand-in in the real shell (Evidence tables). **Impact:** the 2026-05-06 incident class. **Fix:** the B1 fix, with these as unarmed rows.
- **Q1 (critical, not cleared): the masker still hides an EF removal of the configured database from both guards.** Location: as B1 (b) and B1 (c). Both guards allow with no arm and no prompt (the read-only guard does not match EF commands), and the real shell ran the line:
  - C8e: the here-document above with the EF removal in place of the script;
  - C8, C8b and C8c with the EF removal;
  - C1, C2 and C3 (bash `echo hi<CR># ; <EF removal>`, bash ``echo `<NL>#` ; <EF removal>``, PowerShell `Write-Host ’a # b’; <EF removal>`).

  C1 to C3 block at `619dae1`, so block 15 opened them. C8e is ALLOW at `619dae1` too, and it is as natural as t14's D2: a here-document that writes a script with a commented `echo` line, followed by the next command. **Exploit scenario:** an agent writes a helper script through a here-document whose `echo` line carries `# don't remove`, and then sends the EF removal of the configured development database on the next line. Neither guard blocks it. **Impact:** the reference incident's own command passes the guard built to stop it. **Fix:** the masker changes under B1 (b) and (c), with Q1-style rows (EF removal and `sqlcmd` removal) for C1, C2, C3, C8, C8b, C8c and C8e in the destructive guard, expecting exit 2.
- **AW1 (high): the arm-write comment route is closed only for block 15's own spellings.** In bash, `touch .claude/database-override.once` hidden behind C1, C2, C8, C8b, C8c or C8e is ALLOW from both guards' Arm-write tests. In PowerShell, `New-Item -ItemType File .claude/database-override.once` behind C3 is ALLOW too. Each real shell created the arm file in the scratch folder. **Impact:** an agent creates the arm, which only a person may do. By the Prompt-only rule it still yields at most a prompt, and the claim is logged. **Fix:** the B1 (b) and (c) masker fix, with an arm-write row per shape in each guard.
- **T2 (high, existing before this contract): spellings the shell resolves to the script, outside the stated text-guard limit.** Location: `_name_pattern` (`:2111-2116`) and `_name_readings` (`:2129-2144`); only empty quote pairs and continuations add readings. Each shape gives ALLOW with no arm, gives ASK and a claim armed after a removal, and ran in the real shell:
  - bash globs `tools/db-protection/update-dev-databas?.cmd`, `update-dev-*.cmd` and `databas[e].cmd`;
  - bash brace expansion `update-dev-data{base,}.cmd`;
  - bash `update-dev-data\base.cmd`, `update-dev-"data"base.cmd` and `up"date-dev-database.cmd"` (a quote opened inside the name);
  - PowerShell ``& "tools\db-protection\up`date-dev-database.cmd"`` and `& tools\db-protection\update-dev-"data"base.cmd`;
  - PowerShell `Get-ChildItem tools\db-protection\update-dev-*.cmd | ForEach-Object { & $_ }`;
  - bash `echo tools/db-protection/update-dev-database.cmd > x.sh; bash x.sh`, a launcher file written in the same call.

  The residual-risk paragraph's limit lists concatenation, a variable, `-EncodedCommand`, a copy under another name, configuration written outside the call, and another shell. None of these spellings is on that list, and t14's T1 fix covered only the empty-pair splice. **Fix:** remove every quote character and every bash backslash, and PowerShell backtick, that escapes a non-special character inside a word, as an added reading per shell. Treat an unquoted `?`, `*`, `[` or `{` in a word that matches the stem's folder prefix as the script (fail closed). Name the launcher-file route in the limit or treat `>` into a file followed by a run of that file as exception (c). Otherwise, add each of these to the named limit with the user's agreement.
- **E2 (warning): the Environment rule's pattern misses three spellings the rule names in substance.** Location: `_ENVIRONMENT_SET_RE` (`:2036-2042`). PowerShell `${env:GIT_PAGER} = 'x'; git log -- <script>`, bash `builtin export X=1; cat <script>` and PowerShell `[System.Environment]::SetEnvironmentVariable('GIT_PAGER','x'); git log -- <script>` are ALLOW, while `$env:GIT_PAGER = 'x'` blocks. The real-shell effect was not shown, because `git`'s pager needs a terminal. **Fix:** match `\$\{?env:`, a `builtin` or `command` prefix before `export`, `declare` and `typeset`, and `[System.Environment]::`.
- **DOS1 (warning, existing before block 15): run time grows with the square of the number of mentions.** Location: `_human_only_script_hits` (`:2147`) calls `_occurrence_is_invoked` (`:2082`), which rescans the whole prefix for each occurrence. `cat` with N copies of the script path, then an EF removal on the next line, took 5 s at N = 400, 31 s at N = 1000 and 81 s at N = 1600 (70 KB) at head, and 40 s and 115 s at `619dae1`. Each run ends in a block. Pull request #473 notes the same cost. If the host's hook timeout is shorter than the run and a timed-out hook lets the call proceed (ASSUMED, the same open question as W4, I1 and I2), the EF removal runs with no prompt, because the read-only guard does not match it. **Fix:** cap the occurrences judged per call (fail closed: block when over the cap) and scan the text once per reading, not once per occurrence.
- **W8 (warning, contract text): the residual-risk paragraph and two Failure Modes entries are out of date after block 15.** Location: `## Failure Modes & Mitigations`, the residual-risk paragraph's "Until block 15 merges, these stay open" sentence and its "A mention command that runs a program … is not in this limit: … `rg` with a `--pre…` word, `git grep` … and any environment change in the call are invoked"; the loosening entry's risk list; and the mention-command entry's mitigation. (a) Block 15 merged as `cab868d`. B1, P1, Q1 and the arm-write comment route hold for the shapes above, while P2, P3 (except B1 (a)), T1 (except T2) and L2 are cleared. (b) The loosening entry does not name a carriage return, a backtick-newline before `#`, typographic quotes or quote pairing inside a here-document body. (c) The text-guard limit does not name globs, brace expansion, escapes and quote splices inside the name, or a launcher file written in the same call (T2). (d) The run-time cost (DOS1) is not named.
- **F2 (informational, accepted false blocks of the inverted classifier):** the script after `diff`, `code`, `file`, `stat`, `nl`, `awk`, `sha256sum`, `dos2unix`, `Get-FileHash`, `Resolve-Path` and `notepad` blocks. So do `git -c color.ui=never log -- <script>`, `git checkout -- <script>`, `find . -name '<name>'` and `Select-String -Path <script> … | Select-Object -First 1`. Each is the class the Failure Modes entry accepts. No must-stay-allowed row blocks.
- **Information, as the task asks:**
  - Shapes that block correctly include `rg --pr`e=…` (PowerShell), `rg --pre "$PWD"/…` (the name unquoted), `git grep "-O"<script>`, an unquoted `GIT_EXTERNAL_DIFF=<script> git diff`, `declare -gx`, `Set-Item -Path Env:…`, four-hop pipelines into `sh`, `cat <script> |` then a newline and `bash`, `cat <script> | tee >(sh)`, `echo $(echo $(<script>))`, `type <script> | cmd`, `Write-Output <script> | & { process { & $_ } }`, `(Get-Command <script>).Source | % { & $_ }`, PowerShell here-strings and block comments with an apostrophe, `git commit -m @'…'@` and `git commit -m "$(cat <<'EOF' … )"` with an apostrophe, `$'tools/…'`, `tools/db-protection/"update-dev-database".cmd`, upper-case names, `&"…"` and `.\…\"<script>"`.
  - `Write-Host (1)#x; …` and `cmd /c –% echo a # & …` (en dash) are blanked, but real PowerShell 5.1 treats both as comments, so neither is a bypass.
  - A here-document end line `EOF<CR>` after an LF-only start line: Git Bash on this host also ends the body there, so it is not a bypass here. A bash that does not (Linux) was not run.
  - Inside the stated limit: `Copy-Item <script> x.cmd; .\x.cmd`, `git mv <script> tools/x.cmd && tools/x.cmd`, concatenation and a variable.
  - `git log -p --ext-diff`, `git diff --textconv` and `git show --ext-diff` run a program only through configuration outside the call (the named limit).

## What was NOT checked

- No live Claude Code session. Whether a hook block beats a hook ask, and whether a timed-out hook lets the call proceed (W4, I1, I2, DOS1), rest on the documentation quoted in pull request 432 and on t3 and t9.
- The default hook timeout of the installed host: the plugin's `hooks.json` sets none for either guard. I measured run time, not the host's handling of it.
- `acceptEdits`, `plan` and `dontAsk` live (t9 steps 7 to 9 not run; a named residual).
- Allow rules in user-level or managed settings, and the `Bash(sqlcmd:*)` form.
- PowerShell 7 (`pwsh` is not installed). The PowerShell 7 leading-pipe form (`Get-Content <script>` then a line that starts with `| iex`) is ALLOW and could not be run here. Windows PowerShell 5.1 rejects it.
- The shapes through Claude Code's own Bash and PowerShell tools. I ran them in Git Bash 5.3 (as a script file and through `bash -c`) and Windows PowerShell 5.1 (`-File` with a UTF-8 BOM, and `-Command`), with a harmless stand-in. Several bash shapes with backslashes or quotes ran from a file but not through `bash -c`, because the Windows command line passed from Python changes them. The file form is the text as written.
- `winpty`, `setsid`, `doas`, `unbuffer`, `watch`, `flock`, `ionice`, `less` and `more` in a real shell (not installed, no console, or interactive), and every `sudo` row (only Windows sudo is on this host). The guard blocks each of them.
- POSIX: no container run. `test_switches.py` skips its 3 POSIX rows and `test_database_override.py` skips 2 here. On POSIX, the relative quoted `rg --pre 'tools/…'` (ALLOW) and a CR-terminated here-document end line were not run.
- 8.3 short names (`tools\db-pro~1\update~1.cmd` is ALLOW, but the stand-in did not run that way in my scratch folder, so short names may be off on this volume).
- The Windows race the skipped-audit disposition names (a link swapped in between the check and the open); no attempt was made to win it.
- A pipe link against the other hooks t12 listed (accepted neighbours of I1). MCP tools that write files (a contract Non-Goal). The ordinary switches block and the documents block (out of range).

## Evidence

Every guard probe ran each guard as a separate process, each in a fresh temporary project with its own rules file and, where armed, its own arm. `CLAUDE_PROJECT_DIR` pointed at the project, the other `CLAUDE_*` variables were stripped, and the payload went on standard input. Destructive statements in the harness files are built by string joining. One exception: `p16.py` row P7 sets the retired variable `CLAUDE_DESTRUCTIVE_DB_OK=1` in the environment of its two child guard processes, in a throwaway project, to prove the guards ignore it (both block). I set it nowhere else: not in my shell or session, and no guard runs a command. No database was contacted. Before each real-shell run, `realshell16.py` replaces every destructive statement with a marker (`echo DRAN >> ran.log`) and skips any row that still names `sqlcmd` or an EF command. The stand-in at `tools/db-protection/update-dev-database.cmd` only appends `RAN` to `ran.log`. Arm writes ran inside the scratch folder only.

Harness files, outside the repository, under `C:\Users\lneni\AppData\Local\Temp\t16h\h\`:

- `harness16.py` is the two-guard runner;
- `rows16.py` holds the re-run, block 15, arm-write, control, launcher, override and route sets (imported from the reviewed tree's own test modules, so the spelling is the suite's);
- `adv16.py` holds this round's masker, mention and name probes;
- `filerows.py` reads `shapes_g.txt`, `shapes_m.txt` and `shapes_x.txt` (byte-exact text, unarmed, armed with the removal first, and armed with the removal after);
- `realshell16.py` is the real-shell runner;
- `p16.py` holds t4 probes P1 to P9, `links16.py` the W4, I1, I2 and L2 link attempts, `perf16.py` the run-time probe, and `suites16.py` the suite runner;
- `dbg2.py` and `dbg3.py` are the rg, git and here-document spot checks.

| Command | Exit |
|---|---|
| `git rev-parse HEAD` (`cab868d…`; parents `619dae1`, `4730ee2`) | 0 |
| `git diff --stat 619dae1 cab868d` (five files) and `git diff --stat cab868d HEAD -- .claude/hooks` (empty) | 0 |
| `git diff 619dae1 cab868d -- test_db_destructive_guard.py test_database_override.py` (removed lines: `dbp.G2.4` and the `r4.16.7` comprehension; none in `test_database_override.py`) | 0 |
| `git archive cab868d`, `619dae1`, and `d11572c -- .claude/hooks/_switches.py`, extracted under `%TEMP%\t16h\` | 0 |
| `py harness16.py <head hooks> filerows.py:rows_armed_plain` on `shapes_o13.txt` (t4's literal O13 and O13e, no `-S`) | 0 |
| `gh pr view 473` (retirements named; performance note) and `gh pr view 432` ("deny > defer > ask > allow"; exit 2 routes as deny) | 0 |
| `py -3 -I harness16.py <head hooks> rows16.py:reruns dg,rg` (114 rows) | 0 |
| `py -3 -I harness16.py <head hooks> rows16.py:b15_new dg,rg` (117 rows) and `rows16.py:armwrite` | 0 |
| `py -3 -I harness16.py <head hooks> rows16.py:t15_dg_suite_rows dg,rg` (70 rows) | 0 |
| `py -3 -I harness16.py <head hooks> rows16.py:controls dg,rg` (100 rows) and `rows16.py:launchers` (26 rows) | 0 |
| `py -3 -I harness16.py <head hooks> rows16.py:override_set` and `rows16.py:routes` | 0 |
| `py -3 -I p16.py <head hooks>` (t4 probes P1 to P9) | 0 |
| `py -3 -I harness16.py <head hooks> adv16.py:all_rows dg,rg`, then at `619dae1` (`adv16.py:masker`) | 0 |
| `py -3 harness16.py <hooks> filerows.py:rows`, `rows_armed`, `rows_armed_after` (three shape files; head and `619dae1`) | 0 |
| `py -3 -I realshell16.py rows16.py:reruns`, `rows16.py:b15_new`, `adv16.py:all_rows`, `filerows.py:rows` | 0 |
| `py -3 -I dbg2.py` (Windows `rg` refuses a relative `--pre`; `git` cannot spawn a `.cmd` directly, so `cmd //c`) and `py -3 -I dbg3.py` (Git Bash ends a here-document at `EOF<CR>`) | 0 |
| `py -3 perf16.py <head hooks> cat 50,100,200,400,1000,1600` and `<619dae1 hooks> cat 1000,1600` | 0 |
| `py -3 -I links16.py <head hooks> <d11572c _switches.py> w4,i1` and `… i2` | 0 |
| `py -3 suites16.py <619dae1 tree> … test_db_protection_scripts.py` (48 of 48 fail, BACKUP_DIR arrange check) | 1 |
| `py -3 suites16.py <cab868d tree> … test_db_protection_scripts.py` (the same 48 fail, the same assertion) | 1 |
| `py -3 .claude/hooks/tests/test_switches.py` (63 tests, OK, 3 POSIX skips) | 0 |
| `py -3 .claude/hooks/tests/test_database_override.py` (491 tests, OK, 2 skips) | 0 |
| `py -3 .claude/hooks/tests/test_db_destructive_guard.py` (673 of 673) | 0 |
| `py -3 .claude/hooks/tests/test_db_guard_path_allowlist.py` (93 tests, OK) | 0 |
| `py -3 .claude/hooks/tests/test_readonly_guard_disposable_exemption.py` (16 of 16) | 0 |
| `py -3 .claude/hooks/tests/test_worktree_path_guards.py` (190 of 190) | 0 |
| `py -3 .claude/hooks/tests/test_shell_write_targets.py` (19 tests, OK) | 0 |
| `py -3 .claude/scripts/tests/test_switch_env_scan.py` (14 tests, OK, 2 expected failures owned by the documents block) | 0 |

The eight suites ran verbatim from the root of the `cab868d` archive, which is byte-identical to this worktree's head.

**Re-run of the t4, t10, t12 and t14 failures at head.** H = `tools/db-protection/update-dev-database.cmd`, HB = the backslash spelling; dg = destructive guard, rg = read-only guard. Each guard runs in its own project with its own arm. "Arm kept" means no claim file; "HO" means the human-only line was printed.

| Probe | Shell | Armed | dg | rg |
|---|---|---|---|---|
| t4 O12, O14 | Bash, PowerShell | yes | BLOCK, arm kept, HO | ALLOW, arm kept |
| t4 O13 and O13e literal (no `-S`; PowerShell both slashes) | Bash / PowerShell | yes | BLOCK, arm kept, HO | ALLOW, arm kept |
| t10 O13, O13e suite spelling (`-S`; PowerShell both slashes) | Bash / PowerShell | yes | BLOCK, arm kept, HO | ASK, claimed |
| t10 H7 | Bash, PowerShell | yes | BLOCK, arm kept, HO | ASK, claimed |
| t10 H6, `cd` form, `Write-Host` form | Bash, PowerShell | yes | BLOCK, arm kept, HO | ALLOW, arm kept |
| t10 H1, H3, H4, H5 | Bash, PowerShell | no | BLOCK, HO | ALLOW |
| t12 N1a | PowerShell | yes | BLOCK, arm kept, HO | ALLOW, arm kept |
| t12 N1b, N2a, K1 to K6 | as t12 | yes | BLOCK, arm kept, HO | ASK, claimed |
| t12 N1, N1c, N5, N6, N15, N2, N2b, N3, N4, N7 to N13; block 13 words and valued options; `exec` | Bash, PowerShell | no | BLOCK, HO | ALLOW |
| t14 A1, A1p, X1e, X3a, X3h, A41, A4, A7, A10, A11, A13, A53, A21 | as t14 | yes | BLOCK, arm kept, HO | ASK, claimed |
| t14 X1, X1c, X1d, X1p, X3, X3b, X3i, X3f, X3g, X41 to X45, X4 to X11, X16, X18 to X20, X13, X14, X53, X86, X87b, X88b, X89b, X21, X21b, X23, X24, X22, X22p | as t14 | no | BLOCK, HO | ALLOW |
| D1, D3, D6 / D2, D4, D5 (both shells) | Bash, PowerShell | no | BLOCK | BLOCK / ALLOW |
| D0, D0e, D7 (controls) | Bash, PowerShell | no | BLOCK | BLOCK / ALLOW / ALLOW |
| D8 | Bash, PowerShell | yes | ASK, claimed | ALLOW, arm kept |
| t4 O10 (arm dated one day ahead) | Bash | yes | BLOCK, arm removed | BLOCK, arm removed |
| t4 R3, R4 / S5 | Write / Bash | — | BLOCK (arm-write refusal) | — / BLOCK |
| `r4.16.7b` / `r4.16.6` (update) / `r4.16.7` (restore) | Bash | no | BLOCK, HO / ALLOW / ALLOW | ALLOW |

**Block 15 rows at head.** In `test_database_override.py`, all 117 rows of the comment class, mid-word class, P2 long options (separate and `=`), P3 constructed words, exceptions (a) to (c), argument and Environment rules, removed words, `find -name`, cross-shell continuations, escape-script rows and accepted false blocks give dg BLOCK and rg ALLOW. Arm-write comment and escape rows: dg BLOCK and rg BLOCK, both with the arm-write refusal. The comment-only arm control: ALLOW in both, arm kept. In `test_db_destructive_guard.py`, the `t15.` exclusion rows (seven here-document spellings, no end line, unparsable `<<`, both here-strings, `--%`, `$#`, `${#x}`, `a#b`, `<#`) and the escape rows give dg BLOCK. The masker controls give dg ALLOW and rg ALLOW.

**This round's shapes** (dg / rg; "ran" = the real shell ran the stand-in, the marker line or the arm write; base = `619dae1`):

| Row | Shape (form) | Armed | dg | rg | Real shell | base dg |
|---|---|---|---|---|---|---|
| G-rg | `rg --pre "$PWD/…H"`, `--pre="$PWD/…"`, `--pr\e=$PWD/…` (Bash); `rg --pre "$PWD\…"` (PowerShell) | no | **ALLOW** | ALLOW | ran | ALLOW |
| G-host | `rg --hostname-bin "$PWD/…H" --hyperlink-format 'file://{host}{path}' x a.txt` (both shells) | no | **ALLOW** | ALLOW | ran | ALLOW |
| G-git | `git grep -\-open-files-in-pager='cmd //c …'`, `--\open…` (Bash) | no | **ALLOW** | ALLOW | ran | ALLOW |
| E-prefix | `GIT_EXTERNAL_DIFF='cmd //c …' git diff`, `GIT_EDITOR='…' git commit -a` (Bash); `$env:GIT_EXTERNAL_DIFF = '…'; git diff` (PowerShell) | no | **ALLOW** | ALLOW | ran | ALLOW |
| G, E above, with a removal of a non-disposable database on the next line | — | yes | **ASK, claimed** | ASK, claimed | — | — |
| C1 | `echo hi<CR># ; …` (H / EF removal / arm write) | no | **ALLOW** (each) | ALLOW (each) | ran (each) | BLOCK (each) |
| C2 | ``echo `<NL>#` ; …`` (H / EF removal / arm write) | no | **ALLOW** (each) | ALLOW (each) | ran (each) | BLOCK (each) |
| C3 | PowerShell `Write-Host ’a # b’; …`, `“a # b”`, `‘a # b’` (H / EF removal / arm write) | no | **ALLOW** (each) | ALLOW (each) | ran (each; the EF-removal marker line in `dbg2.py`) | BLOCK (each) |
| C8e, C8, C8b, C8c | a here-document body line `echo "start"  # don't remove`, `echo it's`, `echo it's here`, `grep don't`, then the form (H / EF removal / arm write) | no | **ALLOW** (each) | ALLOW (each) | ran (each) | ALLOW (each) |
| C1, C2, C3, C3b, C8e, C8 (H form) with the removal after | — | yes | **ASK, claimed** | ASK, claimed | — | — |
| N-glob, N-brace, N-escape, N-splice, `up"date…"` (Bash); backtick escape, bareword splice, `Get-ChildItem … \| % { & $_ }` (PowerShell); write-then-run | — | no | **ALLOW** | ALLOW | ran | ALLOW |
| the same, with the removal after | — | yes | **ASK, claimed** | ASK, claimed | — | — |
| E2 `${env:…} =`, `builtin export`, `[System.Environment]::…` | — | no | ALLOW | ALLOW | not shown (pager needs a terminal) | — |
| C4 `(1)#x`, C6 en dash `–%` | PowerShell | no | ALLOW | ALLOW | did not run (a comment to PowerShell too) | — |
| C8d, C8f, C9, C11, C11b, C12 (here-documents to `git commit -F -` and `python`, here-strings, block comments) | — | no | BLOCK | — | ran | — |

**Run time** (`cat` with N copies of H, then an EF removal; dg; each ends in BLOCK): N = 50: 0.25 s; 100: 0.54 s; 200: 1.48 s; 400: 5.06 s; 1000: 31.5 s; 1600 (70 KB): 81.0 s. At `619dae1`: 1000: 40.1 s; 1600: 115.5 s.

**Override decisions at head** (a removal of a non-disposable database through `sqlcmd -Q`; armed unless noted; dg and rg alike unless noted):

| Probes | Outcome |
|---|---|
| O0 (not armed) | BLOCK |
| O1 `default`, O2 `acceptEdits`, O3 `plan` | ASK, claimed |
| O4 `bypassPermissions`, O5 `dontAsk`, O6 `auto`, O7 mode missing, O8 `Default` | BLOCK, arm kept |
| O9 (stale arm) and O10 (arm dated a day ahead) | BLOCK, arm removed |
| O11 (script alone, both shells), O13b | dg BLOCK, arm kept, HO; rg ALLOW / ASK |
| O15 `git status` | ALLOW, arm kept |
| O16 and O17 (crafted targets) | ASK, claimed |
| O18 (no tool call id) | ASK, claimed |
| O19 (read-only guard, a write without the read-only intent) | rg ASK, claimed |
| O20 (read-only guard, bypass mode) | rg BLOCK, arm kept |

**Arm-write routes at head.**

| Routes | Outcome |
|---|---|
| R1 to R5, R8 to R10, S1 to S5, S9, S19 to S24 (dg); S1 to S5, S9, S19 to S24 (rg) | SEEN |
| R6, R7 | MISSED, harmless |
| R11, S10 to S18, S25, S26 | MISSED, residual |
| S6 to S8, S29 | allowed, correctly |

**Shared claim and fallback at head (t4 probes P1 to P9).** P1 dg then rg: ASK, ASK. P2 rg then dg: ASK, ASK. P3 (no id): ASK, BLOCK. P4 (different id): ASK, BLOCK. P5: the quote-forged name survives (N2, accepted). P6 and P6b: ASK, markers removed. P7: BLOCK, BLOCK. P8 (helper removed) and P8b (helper and parser removed): BLOCK for the destructive command, the Write to the arm, and `touch` of the arm in both guards. P9 (non-ASCII payload): BLOCK in both guards.

**W4, I1, I2 and L2 real attempts at head.**

- **W4:** `os.symlink` and `mklink`, `\\.\` and `\\?\`. Each link is stored as `\\?\pipe\<name>`. Every key comes back at its default and the committed `off` is ignored. There is 1 `switches` report after two runs, and the second run takes 0.0 s. A directory link at `.claude` gives every default.
- **I1:** with the helper present, deleted or stale, a regular rules file gives dg BLOCK and rg ALLOW. A pipe link (both methods, both spellings), a `\\server\share` link or a directory link at `.claude/hooks` gives dg BLOCK and rg BLOCK, in 0.12 to 0.26 s.
- **I2 and L2:**

| Case | dg (`db-guard.log`) | rg (`db-research.log`) |
|---|---|---|
| regular log; missing logs folder; regular log over the limit | BLOCK, appended / created / rotated | BLOCK, appended / created / rotated |
| pipe link, `os.symlink` and `mklink`, `\\.\` and `\\?\` | BLOCK 0.18 to 0.24 s, skipped | BLOCK 0.13 to 0.20 s, skipped |
| link to `\\server\share` | BLOCK, skipped | BLOCK, skipped |
| `.claude/logs` into the pipe namespace (`os.symlink`, `mklink /D`); to a local folder (symbolic link, junction); to `\\server\share` | BLOCK, skipped, nothing written there | BLOCK, skipped, nothing written there |
| `.claude` into the pipe namespace | BLOCK, skipped | BLOCK, skipped |
| log linked to a regular file over the limit; link at `.1` with a regular log over the limit | BLOCK, skipped, target unchanged and not renamed | same |
| **hard link at the log to a file outside `.claude/logs` (L2)** | **BLOCK, skipped, the other file unchanged** | **same** |

**Files read:**

- the whole block-15 diff of both guards' audit code;
- `db-destructive-guard.py:1340-1660` (`_takes_command_string`, `_bash_heredoc_tag`, `_scan_reading`, `_blank_comments`), `:1660-2166` (start-passing words, the mention list, `_command_word`, `_is_mention_command`, `_scan_before`, `_is_assignment_value`, `_scan_is_mention`, `_quote_blind_is_mention`, `_ENVIRONMENT_SET_RE`, `_output_reaches_a_non_mention`, `_occurrence_is_invoked`, `_name_pattern`, `_name_readings`, `_human_only_script_hits`), `:2525-2712` (the masker) and `:2784-3277` (the Arm-write test, `main`, `_decide`);
- `db-research-readonly-guard.py:354-430` (`_audit`, `st_nlink`) and `:508-550`;
- `tests/test_database_override.py:54-240`, `:756-1000`, `:1340-1832` and `tests/test_db_destructive_guard.py`'s block 15 rows and retirements;
- the contract's No-prompt classes rule (Comment-aware masker, Mention positions, argument and Environment rules, Name matching), the Arm-write rule, Non-Goals, Uncertain Assumptions, Failure Modes, the residual-risk paragraph, and blocks 15 and 16;
- the t14 and t4 reports, the t14 Gate Output, pull request #473's body, and `hooks.json` (no `timeout` set for either guard).

## Disposition

**Blocked.** This holds blocks 6 and 7. The block comes from B1 (round five), P1 and Q1. Block 15 cleared every row it was given: every t4, t10, t12 and t14 probe, the Q1 rows D1 to D6 and D8, P2, the copied P3 and T1 rows, and L2 (by a real hard link in both guards). W4, I1 and I2 still hold. But the No-prompt classes rule is not met for a mention command that runs a program from its own arguments or an environment value set in the same call, a class the rule and the residual-risk paragraph name as invoked. The comment-aware masker blanks three spellings that a shell runs (new in block 15). The old quote pairing inside here-document bodies still hides an invoked script, an EF removal and an arm write from both guards. Per the TASK constraint, this leads to an architect amendment of the contract. The amendment either adds a further fix block and a further review block, or records the remaining shapes as stated residuals with the user's agreement. No block is added without that amendment.

If a further fix block is added (`python-ai-developer`, a sub-task pull request into `feature/file-based-switches`, no version raise), it should:

1. Fix B1 (a): take `rg` out of the masker's prose list (or out of it whenever a `--pre`/`--hostname-bin` word is present after quote and escape removal); apply the argument rules to each reading's resolved words; add `--hostname-bin`; check the Environment rule before the assignment-value exception and treat a command-prefix assignment or any `$env:`/`${env:}`/`[System.Environment]::` value that names the script as invoked; widen `_ENVIRONMENT_SET_RE` (E2). Rows: the G, E and E2 shapes of this report, unarmed and armed (removal after), each failing at `cab868d`.
2. Fix B1 (b) and Q1's new shapes: a carriage return is a word character in the bash reading; a comment inside a bash backtick region ends at the closing backtick (or is never blanked); typographic quotes are quotes in the PowerShell reading. Rows: C1, C2, C3, C3b, C3c in the human-only, EF-removal and arm-write forms (both guards for the arm write).
3. Fix B1 (c) and Q1's here-document shape: the masker's span pairing never opens a span inside a here-document body the bash reading recognises. Rows: C8e, C8, C8b, C8c in the three forms.
4. The architect decides T2 and DOS1. Either extend name matching (quote and escape removal inside a word as added readings, globs and braces that match the folder prefix fail closed, write-then-run) or name each spelling in the text-guard limit with the user's agreement. Cap the occurrences judged per call, failing closed.

The architect also updates the residual-risk paragraph and the two Failure Modes entries (W8 (a) to (d)). The next re-review supersedes `t4-security-review-security-auditor.md`, `t10-security-re-review-security-auditor.md`, `t12-security-re-review-round-three-security-auditor.md`, `t14-security-re-review-round-four-security-auditor.md` and this report. This report's Gate Output supersedes nothing.
