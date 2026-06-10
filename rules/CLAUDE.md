# Scripts — Global Claude Rules

This file applies to all repos under the Scripts directory and cascades into subfolders automatically. Repo-specific instructions should go in a `CLAUDE.md` within that repo's directory.

Static rules live here. Dynamic context (who Joey is, active project state, reference keys) lives in memory — memory is loaded when Claude is opened from this directory or a sub directory and handles things that change over time.

---

## Development Workflow

Always create a GitHub issue BEFORE implementing a bug fix or feature. Never implement first and document later.

1. Spot a bug or issue → create a GitHub issue first (`--assignee J-MaFf --label bug` or `enhancement`)
2. Create a logically named branch tied to that issue
3. Implement on that branch
4. Open a PR referencing the issue (`Fixes #N` in the body), assigned to `J-MaFf` with an appropriate label
5. Wait for the user to merge — never auto-merge unless they explicitly say "merge please" or they're busy/away

**Branch naming:**
- Bug fixes: `fix/<short-description>`
- Features: `feat/<short-description>`
- Docs: `docs/<short-description>`

---

## GitHub PR Conventions

Every `gh pr create` must include `--assignee J-MaFf` and `--label <appropriate-label>`.

- Labels: `bug`, `enhancement`, `documentation`, or another default github label
- PR body must reference the issue with `Fixes #N`
- Pass `--body` using `"$(cat <<'EOF' ... EOF)"` — this correctly renders markdown code fences
- Do NOT pass a raw heredoc directly to `--body` — backslashes render as literals in GitHub markdown

---

## General Preferences

- Concise responses — no trailing summaries, no unnecessary explanation
- Do the implementation work end-to-end: code, commit, PR, review

---

## Platform Awareness

The development machine is macOS (zsh, Homebrew). Scripts in this directory may target macOS, Linux, or Windows.

- **Always check which platform a script targets before writing code** — don't assume macOS conventions for a Windows script or vice versa
- **macOS/Linux scripts:** use bash/zsh, POSIX paths, Unix line endings
- **Windows scripts:** use PowerShell (7+ preferred), Windows paths, CRLF line endings; use Pester for testing
- **Cross-platform scripts:** explicitly handle path separators, line endings, and shell differences
- Claude Code itself runs on macOS — it cannot execute Windows-specific code directly; use a VM or test on a Windows machine
