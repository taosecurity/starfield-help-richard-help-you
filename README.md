# Help Richard Help You

Help Richard Help You is a single web page that tells any PC Starfield player how to collect and send the files a mod author needs to fix a problem. It covers the Papyrus log, the load order (Plugins.txt), the game INI files, crash logs, saves, screenshots, version numbers and a short description of what happened. It also gives four ways to gather everything into one zip, from Richard's free tools to a fully manual method.

Open the site: https://taosecurity.github.io/starfield-help-richard-help-you/

For AI assistants: short instructions are in [AGENTS.md](AGENTS.md).

What's new: see the top of the [live page](https://taosecurity.github.io/starfield-help-richard-help-you/).

## Example

The page's first step turns on the Papyrus log. These lines go in `Documents\My Games\Starfield\StarfieldCustom.ini`:

    [Papyrus]
    bEnableLogging=1
    bEnableTrace=1
    bLoadDebugInformation=1

After you play until the problem happens and quit the game, Way 1 (sf-log-collector) gives you one zip to send. A
run that added the newest save ends like this (from sf-log-collector's own README, on a
made-up test setup):

    Done.
      Package : %USERPROFILE%\Documents\StarfieldLogs\StarfieldLogs-20261120-153652-quest-stuck-at-step-3.zip
      Size    : 0.0 MB, 12 files
      Contents: papyrus 3, gameIni 2, sfseLogs 1, crashLogger 1, pluginsTxt 1, pluginIni 1, consoleTranscripts 1, screenshots 1, saves 1

    Send this zip to whoever asked for your logs. Look inside first if you share it in public.

## What the page shows

- Why a mod author needs your files, and how to turn on Papyrus logging first.
- A table of what to send, where each file is and why it helps.
- A privacy section about your Windows user name and computer name.
- Four ways to collect the files, each with numbered steps and, where useful, a prompt to copy.
- How to send the zip to the mod author.

The page links to [sf-log-collector](https://github.com/taosecurity/sf-log-collector), [papyrus-log-check](https://github.com/taosecurity/papyrus-log-check), [starfield-agent](https://github.com/taosecurity/starfield-agent) and [XGP-save-extractor](https://github.com/Z1ni/XGP-save-extractor).

## Found a mistake?

Open an issue: https://github.com/taosecurity/starfield-help-richard-help-you/issues

## Credits and license

Richard Bejtlich of [Richard Presents Starfield Essentials](https://www.youtube.com/@RichardBejtlich) made this page. It was built with Claude Code. More Starfield tools and references are on the [Richard Presents Development Hub](https://taosecurity.github.io/).

This is an unofficial page, not made or endorsed by Bethesda. Starfield is a trademark of ZeniMax Media.

The page is `index.html`, with its styles and scripts in `assets/` and no external dependencies. It is MIT licensed; see [LICENSE](LICENSE). Starfield and its names, text and data belong to their owners.
