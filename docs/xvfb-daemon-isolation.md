# Keep urxvtd on one X display

**A test can close all live terminals without ever running a kill command.**
Check the daemon socket before starting Xvfb clients, including window
managers that can launch terminals indirectly.

## Why changing DISPLAY is insufficient

`urxvtc` uses `RXVT_SOCKET` to choose the daemon and passes the display for
the new window to that daemon. A single daemon can therefore hold connections
to multiple X servers. Losing even one of those connections can terminate
the daemon and every terminal it hosts. A standalone `urxvt` runs in its own
process. Its lifetime is independent of the shared daemon.

On 2026-12-27 a JWM focus test on gglin inherited the VNC `:1` socket.
The user's default JWM startup launched two `urxvtc` clients on Xvfb `:99`.
At teardown, the `:1` log reported
`urxvt: X connection to ':99' broken, unable to recover, exiting.`
Twenty terminal sessions ended together, including the two test clients.
Subsequent clients reported `Connection refused` on the stale socket.

We verified the mechanism with a private socket and two disposable displays.
With a terminal on each display served by one daemon, stopping the second
server caused the daemon to exit with status 1. A client on the surviving
display then exited with status 2. A fresh daemon restored the listener.
Never use a real desktop or a live daemon for this reproduction.

## Rules for tests and package verification

- Start with a clean environment and temporary `HOME` and `XDG_RUNTIME_DIR`.
  Use a private D-Bus session. Keep test tmux sockets separate too.
- Before starting any client or WM, set `RXVT_SOCKET` to a unique absolute
  path inside a private directory for **each** X server. Simply unsetting it
  permits fallback to `$HOME/.urxvt/urxvtd-<nodename>` (see `man urxvtc`).
- Prefer standalone `urxvt` unless testing daemon mode. In daemon mode start
  a dedicated `urxvtd` inside the test environment, verify the private
  listener, and pass that same socket only to clients on that display.
  Stop only the test daemon before shutting down Xvfb.
- Use `jwm -f` with a minimal test file. Never load a desktop configuration
  that starts real applications. Check wrappers and startup hooks as well
  as the commands under test.

For a tested isolated JWM example, listener checks and recovery, see the
[managed VNC runbook](https://github.com/gpertea/lin-config/blob/devel/vnc-jwm/xvfb-urxvtd.md).
Replacing a dead daemon restores new launches only. Check surviving tmux
sessions separately. Never restart VNC or kill unrelated daemons to recover.
