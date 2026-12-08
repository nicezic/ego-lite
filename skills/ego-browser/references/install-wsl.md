# Use Windows ego lite from WSL

Read this when you run in WSL (`uname -r` contains `microsoft`) and ego lite runs on Windows. There is no Linux build to install: in WSL, `ego-browser` is the Windows `ego-browser.exe` started through WSL interop, so it drives the same Windows browser, task spaces and signed-in profiles.

## Set up the command

First finish the Windows steps in [install-windows.md](install-windows.md), including onboarding. Then link the Windows CLI into WSL once:

```bash
win_cli=$(powershell.exe -NoProfile -NonInteractive -Command '(Get-Command ego-browser.exe -CommandType Application).Source' </dev/null | tr -d '\r')
mkdir -p ~/.local/bin
ln -sf "$(wslpath -u "$win_cli")" ~/.local/bin/ego-browser
```

`</dev/null` keeps PowerShell from consuming the terminal's input. The link points into ego lite's `active_version_dir`, which follows upgrades. With `~/.local/bin` on `PATH`, confirm the command with the Git Bash steps in install-windows.md, and use the Bash section of the guide that `ego-browser skill` prints.

## Paths cross the WSL and Windows boundary

Scripts run in Windows Node, which cannot open WSL paths such as `/home/...` or `/tmp/...`.

- Pass a WSL path to a script, `screenshot({ path })` or an upload as `wslpath -m <path>`: a Windows path with forward slashes, safe inside JavaScript strings.
- Read a Windows path that the CLI or a script returns (`C:/...`) in WSL at `wslpath -u '<path>'`.
- A file only the browser needs, such as an upload the script creates, can go under `os.tmpdir()` in the script, which is the Windows `%TEMP%`.

## Troubleshooting

- **`cannot execute binary file: Exec format error`**: WSL interop is off (`[interop] enabled=false` in `/etc/wsl.conf`). Turning it back on needs `wsl --shutdown`, which stops every WSL process, so ask the user first.
- **`powershell.exe: not found`**: the Windows PATH is not appended in WSL. Run the setup with `/mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe`.
- **The link fails after an upgrade**: run the setup again.
- **Commands fail from an elevated session** (#887): ego lite rejects elevated callers. Run the agent from a terminal that is not running as administrator.
