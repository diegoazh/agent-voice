# agent-voice

Local, privacy-first text-to-speech for coding agents, powered by [Kokoro](https://github.com/thewh1teagle/kokoro-onnx). Speech is synthesized on your machine, and the only network access in agent-voice's own code is the explicit model download (`agent-voice download`). See the [philosophy](docs/philosophy.md) for what that does and does not cover.

**Supported runtime today: Claude Code.** Codex, OpenCode, and Pi are planned but not implemented yet; see [ROADMAP.md](ROADMAP.md).

## Requirements / OS support

- **macOS: supported and tested.**
- **Linux / Windows: not supported yet.** Audio playback uses macOS `afplay`, and focus gating (speak only when the agent's terminal is focused) relies on Ghostty and `herdr`, both macOS-specific here. The synthesis core (Kokoro / onnxruntime) is cross-platform, so supporting other systems needs a portable audio backend and a focus strategy. Contributions welcome.
- Python >= 3.10 and < 3.14, and [`uv`](https://docs.astral.sh/uv/).

## Install

From a local checkout:

```sh
uv tool install --force .
```

Or straight from GitHub:

```sh
uv tool install git+https://github.com/diegoazh/agent-voice
```

Then fetch the Kokoro model files (one-time download):

```sh
agent-voice download
```

## Upgrading

From a local clone:

```sh
git pull --ff-only
uv tool install --force --reinstall .
```

`--reinstall` matters because uv only rebuilds a local directory install when `pyproject.toml` (or `setup.py` / `setup.cfg`) changes, so a code-only change might not be picked up without it.

From GitHub:

```sh
uv tool install --force --reinstall git+https://github.com/diegoazh/agent-voice
```

Check the result with `agent-voice --version`, and see [CHANGELOG.md](CHANGELOG.md) for what changed.

You do not need to run `agent-voice install` again: the hook calls the installed `agent-voice` binary on every event, so new and already-running sessions use the new version. Run `agent-voice osd build` again only if the release notes mention a change to the on-screen display helper.

## Usage

Run `agent-voice --help` for the full list.

**Control**

- `on` / `off` - enable or disable automatic speaking (`off` also stops playback).
- `toggle` - flip automatic speaking (flashes `🔊 on` or `🔇 off` on screen).
- `status` - show settings and whether model files are present. `status --osd` also flashes them on screen.
- `pause` - pause or resume the current utterance.
- `stop` - stop the current utterance.

**Voice and speed**

- `voice [NAME]` - show or set the default voice.
- `lang [es|en]` - show or switch the reading language.
- `speed [up|down]` - show the speed, or step it up/down by 0.25.
- `model [NAME]` - show or set the model variant.

**Speaking**

- `repeat [N]` - re-speak a reply from the agent's transcript (default: the last).
- `say-clipboard` - speak the current clipboard contents.
- `speak` - read text from stdin and speak it.
- `pending-wait [DURATION|off]` - show or set how long a reply may wait for focus.
- `statusline` - print one short line for your own status-line script (see below).

**Setup**

- `download` - download model files (the only network path).
- `install claude` / `uninstall claude` - register or remove the Claude Code hook.
- `keys skhd` - print a hotkey snippet (see below).

## Hotkeys (skhd)

`agent-voice keys skhd` prints a snippet to paste into `~/.config/skhd/skhdrc`. The tool never edits that file. Defaults:

| Hotkey | Action |
| --- | --- |
| `ctrl+alt+q` | stop |
| `ctrl+alt+r` | repeat last reply |
| `ctrl+alt+v` | toggle |
| `ctrl+alt+p` | pause / resume |
| `ctrl+alt+c` | speak clipboard |
| `ctrl+alt+right` | speed up |
| `ctrl+alt+left` | speed down |
| `ctrl+alt+i` | show status on screen |

## Status line

`agent-voice statusline` prints a single short line: `🔊 2.0 ⏩ 1.25x` (volume and speed), or `🔇 voice off` when automatic speaking is disabled. It always exits 0 and prints nothing if the config cannot be read.

`agent-voice statusline` edits nothing: it never touches Claude Code settings or your status-line script. (`agent-voice install claude` does edit Claude Code's `settings.json`: it adds its own `Stop` hook entry; see the [philosophy](docs/philosophy.md#3-minimal-reversible-footprint).) To show the line, append it yourself in your own script:

```sh
echo "$(your stuff) $(agent-voice statusline)"
```

## On-screen display

`agent-voice speed up|down` and `agent-voice volume up|down` (what the hotkeys run) flash the new value on screen for about a second, e.g. `⏩ 1.5x` or `🔊 1.2`, also when the value is already at its limit. `agent-voice toggle` flashes `🔊 on` or `🔇 off`, and `agent-voice status --osd` flashes the state with volume and speed, e.g. `🔊 on · vol 1.2 · speed 1.5x`, and stays about 2 s because it carries three values. The bare `speed` / `volume` forms, bare `on` / `off`, `pause` and plain `status` show nothing.

The display is a small native helper that must be built once, so it requires `swiftc` (Xcode Command Line Tools: `xcode-select --install`). Run `agent-voice osd build` (it also happens as the last step of `agent-voice install`, which never fails because of it). The command prints the binary path, which is cached under `~/.config/agent-voice/osd/`; if the build fails it prints the reason and exits non-zero. Until the binary exists, or if anything goes wrong, the hotkeys still work and just skip the display; they never compile anything themselves. After [upgrading](#upgrading), run `agent-voice osd build` again if the helper changed. A new display replaces one that is still on screen, and the helper always exits within 3 seconds. Set `AGENT_VOICE_OSD=0` to turn it off.

## Privacy

Speech is synthesized locally. The only network access in agent-voice's own code is `agent-voice download`, which fetches the model files. Reply text is not written to disk, but synthesized audio is written briefly to temporary files. Native dependencies (onnxruntime, espeak-ng) are not audited. Details and limits: [docs/philosophy.md](docs/philosophy.md).

## Philosophy

Local by design, a small and reversible footprint, and no unproven claims: every statement in [docs/philosophy.md](docs/philosophy.md) points to the code or CI that backs it, and the same page lists what is not promised. Third-party licences (including GPL-3.0 components pulled in through dependencies) are in [docs/third-party-licences.md](docs/third-party-licences.md).

## Development

```sh
uv sync          # create .venv and install runtime + dev dependencies
uv run pytest    # run the tests
```

Design notes: [docs/design.md](docs/design.md).

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## License

[MIT](LICENSE) (c) 2026 Diego A. Zapata Häntsch
