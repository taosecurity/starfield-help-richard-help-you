# AGENTS.md: Help Richard Help You

Instructions for AI assistants working with this repository.

1. **What it is:** one static web page, `index.html`, published with GitHub Pages at https://taosecurity.github.io/starfield-help-richard-help-you/. It has no build step in this repository, no scripts to run and no network calls except links.
2. **What it says:** how a PC Starfield player turns on Papyrus logging (three lines in `StarfieldCustom.ini`), which files to send a mod author, where they are, how to hide the Windows user name, and four ways to collect them into one zip.
3. **How the content maps to the tools:**
   - Way 1 uses sf-log-collector (https://github.com/taosecurity/sf-log-collector): double-click `Collect-StarfieldTestLogs.cmd` after quitting the game; answer `y` for the newest save and `y` to hide the user name (`-Redact`).
   - Way 2 gives an AI assistant a prompt that downloads sf-log-collector, follows its AGENTS.md, runs it with `-NoPrompt -Redact -IncludeSaves`, and then runs papyrus-log-check (https://github.com/taosecurity/papyrus-log-check) on the zip.
   - Ways 3 and 4 need no tools.
4. **Helping a player:** point them to the page, and read what you propose to run before they allow it. Do not ask them to paste logs into a chat unless they agree, and remove their Windows user name first.
5. **Corrections:** open an issue at https://github.com/taosecurity/starfield-help-richard-help-you/issues.
