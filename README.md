# DEX for Hermes

A personal assistant profile for [Hermes Agent](https://hermesagent.com/docs/). Start a new topic without getting a recap of the last one. Return to a project by name and ask DEX to check the last handoff against the actual files.

## Install

Use a Hermes version with `hermes profile install`. Review the files, then run:

```sh
hermes profile install https://github.com/mikhaelcd/dex-hermes
hermes -p dex chat
```

Already have a `dex` profile? Add `--name dex-workspace` to the install command and use `hermes -p dex-workspace chat`. Avoid `--force`. If asked to configure a model, run `hermes -p dex model` with your own provider. In Desktop select the installed profile and start a new chat.

## Try it

- **Status:** “Check the handoff against this workspace. Do not edit anything.”
- **Quick pass:** “Quick pass: identify the largest risk in this plan.”
- **Persistent mode:** “Reconcile these two inventories, resolve discrepancies you can verify and flag the rest.”
- **Change subject:** “Unrelated question: how do I store fresh basil?”

## What you get

`SOUL.md` defines the assistant. Six skills cover delivery (`dex-work`), bounded iteration (`dex-persistent`), parallel work (`dex-team`), evidence (`dex-research`), project resumption (`dex-continuity`) and durable preferences (`dex-learning`). No scheduled jobs, model settings, credentials or personal history included.

These are model instructions, not access controls. Use separate sessions or profiles for stronger separation. Changing topics does not cancel running jobs. Delegation and tools depend on your Hermes configuration and may incur model costs. Persistence ends with the available runtime.

## Optional ∞ Persistent Mode

Version 1.1 bundles the [standalone Persistent Mode plugin](https://github.com/mikhaelcd/hermes-persistent-mode). Do not install the second copy if you have the bundled one. Enable the backend with `hermes -p dex plugins enable persistent-mode --no-allow-tool-override` and turn on **Persistent Mode** in Hermes Desktop under Hermes Market → Plugins → Installed. Reopen Desktop if the plugin has not been discovered. The desktop control is app-wide. The extra verification hook runs only for profiles where enabled.

Click ∞ in the composer before sending. Off by default. This requests an extra quality pass and can consume more tokens. Turning it off restores normal DEX behavior, including its existing dex-persistent skill. Does not change models, grant permission, launch jobs or extend deadlines. The button acts on subsequent messages, not work already running.

## Update

Review changes first. `hermes profile update dex` replaces distribution-owned files. Back up local customizations before updating. Use your chosen profile name if different.