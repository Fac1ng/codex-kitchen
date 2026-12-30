<h1 align="center">Codex Kitchen</h1>

<p align="center"><strong>What are your Codex agents working on?</strong></p>
<p align="center">Your main agent is the head chef. Each subagent gets a cook of its own.</p>
<p align="center">
  <a href="https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip"><strong>Download for Mac</strong></a> ·
  <a href="https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/Codex-Kitchen-v3.mp4">40-second film (Chinese captions)</a> ·
  <a href="README.md">简体中文</a>
</p>

<p align="center">
  <img src="media/kitchen.gif" width="810" alt="New cooks join the head chef. Hovering reveals a task and its steps. The final scene shows a roster of 128 helpers.">
</p>

**[v1.9.4 preview](https://github.com/Fac1ng/codex-kitchen/releases/tag/v1.9.4)** for local chats in the Codex desktop app on macOS 14 or later. This build is ad hoc signed and has not been notarized by Apple. macOS may block it. Read the [installation and verification guide](INSTALL.en.md) first.

## Meet your crew

- **Hover to see the task.** A short card shows the agent’s name, state and available task summary. Expand or pin it to read the latest action or update.
- **Follow real milestones.** If a plan is available, the bar tracks completed steps such as 3 of 5. A moving blue segment means the total is unknown. Each cook serves a dish on completion and stays on the roster for the rest of the turn.
- **Find the blockers.** Blue means working and green means idle. Select the red warning count or orange clock count to find errors or requests awaiting confirmation.

The head chef is counted separately. We tested simulated layouts for every roster size from **0 to 128 helpers**. Your Codex environment determines how many agents can run at once.

## Try it

1. Download the [Universal ZIP](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip), check its [SHA-256](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/SHA256SUMS.txt) and unzip it on your Mac. Move the entire `codex-kitchen` folder into `~/.agents/skills/`. If you already have a copy, [quit and update it in place](INSTALL.en.md).
2. Open `assets/Kitchen.app` inside that folder and return to an existing local chat. You can also invoke `$codex-kitchen show` in Codex.
3. Hover and select **…** to play a simulated demo of arrivals, position changes and deliveries. Select **×** to hide the kitchen. Open the same app again to bring it back.

The kitchen hides when it detects a file preview, web panel or bottom panel in the current chat. It returns after the last panel closes. The interface follows the Codex language and supports 66 locales.

<details>
<summary>Preview eight interface languages</summary>

![Cards in Chinese, English, Japanese, Korean, French, German, Hindi and Arabic](media/languages.png)

Names and task text stay in their original language.

</details>

## Privacy and usage

The app reads local Codex indexes, pane visibility flags and language settings. It makes no model requests, starts no agents and uploads no conversations. **Opening the app and using its menu costs no model tokens.** Invoking the Skill in a chat uses normal chat tokens.

The overlay runs without Accessibility, Screen Recording, Input Monitoring or Full Disk Access. Hide it before screen sharing as cards can show filenames and excerpts of replies. Changes to Codex’s local storage or unusual layouts may affect detection.

[Install, troubleshoot and uninstall](INSTALL.en.md) · [Release history](CHANGELOG.md) · [Send feedback](https://github.com/Fac1ng/codex-kitchen/issues/new/choose) · [Report a security concern privately](SECURITY.md)

Codex Kitchen is an independent project unaffiliated with OpenAI. This repository hosts guides, demos and compiled downloads. The core source is private.
