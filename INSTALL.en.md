# Install on macOS

[Home](README.en.md) · [简体中文](INSTALL.md) · [v1.9.4 release](https://github.com/Fac1ng/codex-kitchen/releases/tag/v1.9.4)

## Choose one ZIP

Use macOS 14 or later on a Mac with Metal support. Open an existing local chat in the Codex desktop app. This preview is available for macOS only.

| Mac | Download |
| --- | --- |
| Intel, mixed Macs or unsure | [Universal · 709 KB](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen-universal.zip) |
| Apple silicon, including the M series | [Apple silicon · 410 KB](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/codex-kitchen.zip) |

Both ZIPs contain a complete Skill. GitHub’s automatic **Source code** archives contain only public documentation and media. The Universal binary includes arm64 and x86_64. Hardware tests ran on Apple silicon only.

**This preview is ad hoc signed and has not been notarized by Apple.** The signature checks the integrity of the bundle and cannot establish the publisher’s identity. Verify the source. If macOS blocks the app, stop and read [Apple’s guidance](https://support.apple.com/en-us/102445). Keep system protections enabled.

## Verify and install

1. Open Terminal in the download folder. Run `shasum -a 256 codex-kitchen-universal.zip` or substitute `codex-kitchen.zip` for the smaller package. Compare the entire result with the matching [SHA-256 entry](https://github.com/Fac1ng/codex-kitchen/releases/download/v1.9.4/SHA256SUMS.txt). Stop if it differs.
2. Unzip the file in Finder. Press **⇧⌘G** and enter `~/.agents/skills/`. If the directory is missing, create it with `mkdir -p ~/.agents/skills` in Terminal.
3. Move the complete `codex-kitchen` folder into that directory. Check that `~/.agents/skills/codex-kitchen/SKILL.md` exists alongside `assets/Kitchen.app`. Avoid an extra enclosing folder.
4. Double-click `assets/Kitchen.app` and bring a local Codex chat to the front. You can also invoke `$codex-kitchen show` manually. Restart Codex if the Skill list has not refreshed.
5. Hover over the chef, open **…** and choose the demo. It uses simulated tasks, creates no agents and returns to the current chat automatically.

## Controls

| Goal | Action |
| --- | --- |
| Read the whole task | Hover, expand the card and pin it |
| Make room | Collapse the kitchen and click the cutlery icon to restore it |
| Hide or reopen | Click **×** to hide, then open the same app again |
| Stop the app | Choose **Quit** from **…** |
| Interpret progress | A moving blue segment means the total is unknown. Plan steps and reported percentages can lag. Neither predicts the time left |

<details>
<summary>Local commands without a chat message</summary>

From the installed folder, run the read-only diagnostic. Adjust the first line for a custom installation.

```sh
cd ~/.agents/skills/codex-kitchen
/bin/bash ./scripts/kitchen doctor
```

Other actions include `show`, `hide`, `quit`, `status`, `layout`, `demo`, `quiet` and `motion`. For a custom `CODEX_HOME`, run the script in an environment with that same absolute path.

</details>

## When the kitchen is missing

- Bring Codex to the front, allow enough window space and open a local chat that has messages. The home page, empty chats, cloud tasks and ambiguous account indexes may provide no usable data.
- Close file, browser and bottom panels in that chat. If you used **×**, open the same app again.
- Detection depends on state saved by Codex. Unusual sidebars, delayed updates and client changes can affect it. Keep your data intact and [report the symptom](https://github.com/Fac1ng/codex-kitchen/issues/new/choose) with the diagnostic category from `doctor`.

## Privacy

The app queries local chat indexes, pane visibility and language settings in read-only mode. It estimates navigation from window bounds, pointer position and primary button state near the sidebar while Codex is in front. It keeps no click history, reads no draft or preview body, takes no screenshots and uploads no chats. Hide the kitchen before sharing your screen because cards can show names, filenames and excerpts of replies.

No Accessibility, Screen Recording, Input Monitoring, Full Disk Access or API key is required. Decline unexpected access prompts and check the installation and profile paths. Keep chat databases, full logs, personal paths and credentials out of public reports.

## Update, roll back or remove

Choose **… → Quit** in the old copy. Back up the entire folder outside all Skill directories, then move the complete replacement into the same location. Keep a single copy. Early private builds and the GitHub preview use different app identifiers, so quit the previous build before switching. Keep using `~/.codex/skills/` if that is where the previous version was installed.

To roll back, quit and restore the backup. To remove, quit and move the `codex-kitchen` folder out of the Skill directory. Leave other skills and Codex data intact.
