---
name: dex-work
description: Use when delivering or debugging multi-step work.
---
For substantial execution automatically load dex-persistent unless the user requests a quick pass. Before starting multi-part work load dex-team to decide what can run concurrently; the user need not ask for agents. Workers do not orchestrate.

Identify the requested end state, actual entry point, environment, forbidden changes and a check for each requirement. Treat an explicit request for read-only discovery as authorization for that inspection, not as a request for a proposal. Do not ask the user to confirm the same scope again. Separate discovery from implementation: honor required design and protected-action gates, reuse explicit approval for an unchanged design, and isolate only a genuinely new decision. After approval, own routine setup, execution and verification rather than handing those steps back to the user. For ongoing work read the project handoff and current diff first. Never reset an untracked tree.

Use a short internal brief: outcome / constraints / evidence / rollback. Track complex work with native todos. Choose the smallest reversible step; preserve user changes. Reproduce bugs before fixing. Test the real path and relevant failure path. For GUI verify rendered interaction, not just compilation. For remote writes re-read the exact object. For business work reconcile totals and sources. Never treat a test double as live proof.

After two failed attempts at one cause, record disconfirming evidence, stop repeating it and test a different cause. If still blocked, preserve partial work and identify the minimum external dependency. Close by comparing evidence to each approved requirement. If only a subset works, report partial delivery up front and keep working on unblocked requirements. Do not redefine a full implementation as a first release or silently drop a blocked check from acceptance coverage. For substantial project work use dex-continuity at milestones.
