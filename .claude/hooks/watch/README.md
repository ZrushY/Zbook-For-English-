Hook script vendored from https://github.com/bradautomates/claude-video (MIT licensed, see LICENSE in this directory).

Wired into `.claude/settings.json` as a project-scoped `SessionStart` hook. It's read-only status output: checks whether `ffmpeg` / `yt-dlp` are installed and whether `~/.config/watch/.env` has a Groq or OpenAI key, and prints a one-line hint if something's missing. It does not install anything automatically — run `python3 $CLAUDE_PROJECT_DIR/.claude/skills/watch/scripts/setup.py` once to install `ffmpeg`/`yt-dlp` and scaffold the config file.
