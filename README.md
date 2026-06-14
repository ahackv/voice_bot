# Voice Bot

Voice Bot is a local Python assistant for this workspace. It can answer basic
questions about itself, run defensive web searches, save and restore local chat
history, and run a slow background code-writing demo that shows generated code
appearing over time.

## Current Status

The bot now has these working pieces:

- a command-line chat interface
- a self-description profile that reports runtime, capabilities, limits, and
  useful commands
- web search through public DuckDuckGo endpoints, with fallback handling for
  empty or failing search responses
- local conversation storage in `.voice_bot/conversation.json`
- latest-chat restore through a message intent and a CLI flag
- a background slow-build worker with `run`, `stop`, and `working` commands
- a manual editing file that shows the generated demo code as it is written
- best-effort WakaTime heartbeats for background-generated code when
  `wakatime-cli` is available
- macOS idle-sleep prevention while the slow-build worker is running, when
  `caffeinate` is available

At the time this README was updated, the slow-build worker is active. It is on
stage `1/24`, source commit `e612812` from
`https://github.com/max1vol/voice-ai-bot.git`, writing `.env.example` into
`slow_build_demo/repo/`.

## What Has Been Done

The first version of the project was a small stateless assistant. It has since
been expanded into a local tool with persistent chat, search, and a background
code-evolution demo.

The chat side now saves normal turns to a JSON transcript. The restore command
can print the saved chat without adding another history entry. Both
`restore latest chat` and common variants such as `restore last chat` are
recognized by the bot.

The search side now avoids vague internal failures. It uses public DuckDuckGo
routes and formats successful results with titles, URLs, and snippets. If a
search endpoint fails or has no usable result, the bot returns a clear message
instead of pretending the answer exists.

The slow-build side now uses real Git history. It fetches
`max1vol/voice-ai-bot`, builds one stage per commit, and replays the commits
from oldest to newest. Each stage writes changed text/code files into
`slow_build_demo/repo/`, applies deletions when files are removed, skips binary
assets, and updates `slow_build_demo/MANUAL_EDITING_SECTION.md` so the current
snapshot can be watched from PyCharm.

The worker writes slowly by design. It writes 1-5 lines, waits two minutes, and
then continues. The batch size depends on the text being written. Dense code
gets smaller batches, while simpler text can be written in larger batches.

## What It Will Do Next

The active slow-build worker will continue the current stage until all text
from commit `e612812` is written. After that, it will move to stage `2/24` and
continue replaying the remaining repository commits in order.

For each upcoming stage, it will:

- fetch or reuse the cached source repository
- identify files changed by the next commit
- write text/code files into `slow_build_demo/repo/`
- skip binary files that cannot be written as plain text
- remove files that were deleted by that commit
- refresh `slow_build_demo/MANUAL_EDITING_SECTION.md`
- send quiet WakaTime heartbeats if the CLI is configured
- keep reporting `True` from the `working` command while the worker is alive

After the final commit has been replayed, the worker will stay alive until the
`stop` command is run. It does not exit automatically after the last write.

The next useful project improvements are:

- add a clearer progress summary for the slow-build run, including stage,
  file, line, and estimated remaining time
- add a safe speed-control option so the demo can be slowed down or sped up
  without editing code
- add optional microphone and speaker support once the text workflow is stable
- add richer local memory controls for saved conversations
- add stronger search tests for network failure, empty responses, and fallback
  formatting

## Commands

Run these from the project root:

```sh
python3 run_voice_bot.py "who are you"
python3 run_voice_bot.py --search "Python voice assistant examples"
python3 run_voice_bot.py --restore-latest-chat
python3 run_voice_bot.py --interactive
```

The executable wrapper also works when executable scripts are available:

```sh
./voice-bot "who are you"
./voice-bot --restore-latest-chat
./voice-bot --interactive
```

Slow-build commands:

```sh
python3 run_slow_build.py run
python3 run_slow_build.py working
python3 run_slow_build.py stop
```

`working` prints exactly `True` or `False`.

## Chat History

Chat turns are saved to `.voice_bot/conversation.json` by default. That folder
is local-only and should not be committed.

Use a different file with either:

```sh
VOICE_BOT_CONVERSATION_FILE=/path/to/conversation.json python3 run_voice_bot.py --restore-latest-chat
```

or:

```sh
python3 run_voice_bot.py --conversation-file /path/to/conversation.json --restore-latest-chat
```

Inside interactive mode, type:

```text
restore latest chat
```

## Slow-Build Output

The slow-build worker writes generated files into:

```text
slow_build_demo/repo/
```

Keep this file open to watch the latest generated snapshot:

```text
slow_build_demo/MANUAL_EDITING_SECTION.md
```

The real working package stays outside the demo folder in:

```text
voice_bot/
```

## WakaTime

If `wakatime-cli` is available, the slow-build worker sends best-effort
heartbeats under the `voice_bot_slow_build` project. WakaTime failures do not
break `run`, `stop`, or `working`.

Disable WakaTime heartbeats with:

```sh
VOICE_BOT_WAKATIME_DISABLED=1 python3 run_slow_build.py run
```

Use a specific CLI binary with:

```sh
VOICE_BOT_WAKATIME_CLI=/path/to/wakatime-cli python3 run_slow_build.py run
```

## Mac Sleep

When possible, the launcher wraps the background worker with:

```sh
caffeinate -dimsu
```

That helps prevent normal idle sleep while the worker is running. It does not
override every MacBook lid-sleep scenario. Closing the lid can still force
sleep unless the Mac is plugged in and using a supported closed-display setup.

## Validation

Run the test suite with:

```sh
python3 -m unittest
```
