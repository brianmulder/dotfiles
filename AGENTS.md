# Personal dotfiles

WSL-first GNU Stow packages mirror $HOME. Keep Windows support additive. Prefer XDG defaults and one behaviour across shells and tmux. Keep secrets, Codex state and private subscriptions out of git. Never adopt private files by accident.

For nontrivial work run scripts/dotfiles-doctor or scripts/dotfiles-doctor-windows.ps1 before and after. Diagnose PATH in the failing process. Record new pitfalls in the doctor and document keymaps in README.md. See docs/agent-reference.md for setup, shell and editor details.

Preserve unrelated changes. Use a clean worktree if needed. Validate before committing. This repo uses main directly, no PRs. Respect the current authorisation for pushes.
