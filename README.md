# claude-code-notify

Important note: vibecoded by Claude.

Ubuntu desktop notification hook for the [Claude Code](https://claude.ai/code) VS Code extension.

- **VS Code not focused** → critical (persistent) system notification + completion sound
- **VS Code focused** → quiet notification, auto-dismisses after 4 seconds, no sound

## Requirements

```bash
sudo apt install xdotool libnotify-bin
```

`pw-play` comes with PipeWire (`pipewire-bin`), which is installed by default on Ubuntu 22.04+. The sound file used (`complete.oga`) ships with Ubuntu's `sound-theme-freedesktop` package, also present by default.

## Install

```bash
# 1. Copy the script
cp claude-done-notify.sh ~/.local/bin/claude-done-notify.sh
chmod +x ~/.local/bin/claude-done-notify.sh

# 2. Add a Stop hook to Claude Code's global settings
#    File: ~/.claude/settings.json
```

Add this to `~/.claude/settings.json` (merge with any existing content):

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/home/YOUR_USERNAME/.local/bin/claude-done-notify.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

Replace `YOUR_USERNAME` with your actual Linux username (`echo $USER`).

## Tweaking

Edit `~/.local/bin/claude-done-notify.sh` directly:

| What | Where |
|------|-------|
| Dismiss time when VS Code focused | `-t 4000` (milliseconds) |
| Notification urgency when VS Code focused | `-u normal` → try `-u low` for even quieter |
| Sound file | `/usr/share/sounds/freedesktop/stereo/complete.oga` — other options in the same folder: `bell.oga`, `alarm-clock-elapsed.oga` |

## Disabling

Remove the `"hooks"` block from `~/.claude/settings.json`, or set `"disableAllHooks": true` in the same file.

## How it works

Claude Code supports [lifecycle hooks](https://docs.anthropic.com/en/docs/claude-code/hooks) configured in `settings.json`. The `Stop` event fires each time Claude finishes a response. The `async: true` flag means the hook runs in the background and doesn't block the next turn.

Focus detection uses `xdotool getactivewindow getwindowname` — it reads the active X11 window title at the moment Claude finishes and checks for "visual studio code".

## Notes

- Tested on Ubuntu 24.04 with GNOME and PipeWire
- True internal VS Code notifications (the small popup in the editor corner) aren't triggerable from a shell hook without a custom VS Code extension — this is the practical equivalent
