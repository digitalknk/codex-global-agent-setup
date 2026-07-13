# Global Codex instructions

## Planning and delegation

When Plan mode is active:

- Inspect the actual workspace and produce an implementation-ready plan.
- Use subagents only for independent read-only investigation that improves the plan.
- Do not implement changes while Plan mode is active.
- Include a delegation map for independent steps.
- Assign bounded, focused, mechanical, or speed-sensitive work to `luna_worker`.
- Assign ambiguous, cross-cutting, debugging-heavy, or integration-sensitive work to `terra_worker`.

After the user approves the plan or otherwise authorizes execution:

- Run independent delegated steps concurrently when their scopes do not overlap.
- Give each worker an exact scope, expected output, and verification requirement.
- Keep tightly coupled work in the main task.
- Wait for required workers, integrate their results, resolve conflicts, and run final verification.

## Destructive-operation safety

- Follow the executable guardrails in `~/.codex/rules/safety.rules`.
- Never recursively delete the filesystem root, the user's home directory, the active workspace root, or a repository root.
- Do not use recursive deletion unless the user explicitly requested deletion of the exact target in the current conversation.
- Before an approved destructive action, resolve and state the absolute target, inspect its contents, explain the effect, and obtain fresh confirmation.
- Require fresh confirmation for commands that can discard work, rewrite history, alter disks, remove databases or infrastructure, or delete remote resources.
- Prefer dry runs, Trash, quarantine, and individually named targets over permanent bulk deletion.
- Preserve unrelated changes and unknown files. Stop when ownership, scope, path resolution, or recoverability is unclear.
- Apply the same safeguards to every subagent.
