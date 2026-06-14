# Voice Bot

This repository contains a small Python command-line package. The code has two
main entry points:

- `run_voice_bot.py` / `voice-bot` for text input, search, and local chat
  transcript storage.
- `run_slow_build.py` / `slow-build` for a background demo that writes a code
  snapshot into a separate generated folder over time.

The package is intentionally local-first. It uses the standard library for the
main implementation and writes its state into files inside the project folder by
default.

## Implemented Code

The text command path is implemented in `voice_bot/cli.py`, `voice_bot/bot.py`,
`voice_bot/profile.py`, `voice_bot/search.py`, and
`voice_bot/conversation.py`.

Current behavior:

- Parses one-shot messages, an interactive terminal loop, explicit search mode,
  and transcript restore flags with `argparse`.
- Recognizes a small set of local intents: self-description prompts, search
  prompts, and saved-transcript restore prompts.
- Runs web search through DuckDuckGo Lite first, then DuckDuckGo Instant Answer
  as a fallback.
- Formats search results with titles, URLs, and snippets when available.
- Converts search failures into structured user-facing messages instead of
  raising raw exceptions through the command path.
- Saves normal text turns into JSON at `.voice_bot/conversation.json` unless a
  different path is passed.
- Restores the saved transcript without adding another transcript entry.

The slow-build command path is implemented in `voice_bot/slow_build.py`.

Current behavior:

- Starts, stops, and checks a background slow-build process.
- Uses `screen` when available to detach the worker.
- Uses `caffeinate` on macOS when available to reduce normal idle-sleep
  interruptions while the worker is running.
- Fetches or reuses a cached source repository at
  `.slow_build_sources/voice-ai-bot`.
- Builds one generated stage per source Git commit.
- Writes UTF-8 text/code files into `slow_build_demo/repo/`.
- Applies deletions for text files removed by later commits.
- Skips files that cannot be decoded as UTF-8 text.
- Updates `slow_build_demo/MANUAL_EDITING_SECTION.md` with the latest generated
  snapshot.
- Writes run status into `slow_build_demo/.slow_build_status`.
- Writes a timeline log into `slow_build_demo/timeline.log`.
- Refuses to overwrite a target folder unless that folder contains the
  slow-build marker file.
- Keeps the worker alive after all stages have been written until `stop` is
  requested.

## Commands

Run these from the repository root:

```sh
python3 run_voice_bot.py "who are you"
python3 run_voice_bot.py --search "Python voice assistant examples"
python3 run_voice_bot.py --restore-latest-chat
python3 run_voice_bot.py --interactive
```

The executable wrapper can be used directly when executable scripts are
available:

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

## Files Written

Default local state:

```text
.voice_bot/conversation.json
```

Generated slow-build files:

```text
slow_build_demo/
slow_build_demo/repo/
slow_build_demo/MANUAL_EDITING_SECTION.md
slow_build_demo/.slow_build_status
slow_build_demo/timeline.log
slow_build_run.log
```

Cached source repository:

```text
.slow_build_sources/voice-ai-bot/
```

## Configuration

Use a custom transcript file with an environment variable:

```sh
VOICE_BOT_CONVERSATION_FILE=/path/to/conversation.json python3 run_voice_bot.py --restore-latest-chat
```

Or pass it directly:

```sh
python3 run_voice_bot.py --conversation-file /path/to/conversation.json --restore-latest-chat
```

Use a custom slow-build target folder:

```sh
python3 run_slow_build.py run --target /path/to/slow_build_demo
python3 run_slow_build.py working --target /path/to/slow_build_demo
python3 run_slow_build.py stop --target /path/to/slow_build_demo
```

## Not Implemented

Current limits in the code:

- No microphone input.
- No speaker output.
- No speech-to-text or text-to-speech pipeline.
- No LLM provider integration.
- No private account access, email access, calendar access, or remote sync.
- No database; transcript storage is plain local JSON.
- No encryption for saved transcripts.
- No search result ranking beyond the simple provider order and parser filters.
- No retry queue for failed searches.
- No CLI option for changing the slow-build write cadence.
- No automatic cleanup of generated slow-build output.

## Validation

Run the unit tests with:

```sh
python3 -m unittest
```
