# AGENTS.md

Instructions for coding agents working in this repository. `CLAUDE.md` is a symlink to this file.

## What this is

A Bash fan controller for Dell PowerEdge servers. It reads CPU temperatures from the iDRAC and either sets a fixed
fan speed or hands control back to Dell's automatic profile once a temperature threshold is crossed.
It ships as a Docker image and as a Proxmox LXC installer.

This repo derives from the public upstream `tigerblue77/Dell_iDRAC_fan_controller_Docker` (history before 2023
is upstream's). Local additions: Redfish control (`CONTROL_METHOD`), the Proxmox LXC scripts, and the iDRAC
admin-user workaround. Keep the upstream-shaped parts (Dockerfile, env-var interface, main loop) compatible
and avoid restructuring them.

## Layout

- `Dell_iDRAC_fan_controller.sh`: the controller (IPMI raw commands, Redfish OEM fallback, main loop).
- `Dockerfile`: Ubuntu image with `ipmitool curl jq`; runs the controller as CMD.
- `proxmox/create_idrac_fan_controller_lxc.sh`: run as root on a Proxmox host; creates a Debian LXC with a systemd service.
- `proxmox/idrac-status.sh`: status/temperature readout installed into the LXC as `idrac-status`.
- `.github/workflows/docker-image.yml`: builds and pushes the image on every push to `master`.

## Verify

There is no test suite. Before proposing a change:
- `bash -n <script>` on every edited shell script (and `shellcheck` if it is installed).
- `docker build -t idrac-fan-test .` when the Dockerfile or the controller changes.
- Do not run the scripts against a real iDRAC or Proxmox host to "test". They change fan speeds and can
  create or modify iDRAC user accounts.

## Gotchas

- The env var `CPU_TEMPERATURE_TRESHOLD` is misspelled on purpose: it is the public interface (README,
  Dockerfile, LXC env file). Do not rename it.
- Hardware safety: on exit the controller must restore the Dell dynamic fan profile (`gracefull_exit` trap,
  plus `apply_Dell_profile` when the threshold is crossed). Never remove or weaken that path.
- The LXC installer does not copy the local scripts. It downloads `Dell_iDRAC_fan_controller.sh` and
  `proxmox/idrac-status.sh` from `master` on raw.githubusercontent.com, so anything merged to `master` goes
  live for new installs at once. If you move or rename those files, update the URLs in the installer too.
- The image name is inconsistent: CI pushes `tigerblue77/dell_idrac_fan_controller`, the README `docker run`
  examples use `rpbush/dell_idrac_fan_controller_docker`, and the compose examples use the tigerblue77 image.
  Do not "fix" this without the owner's decision.
- Defaults like `root`/`calvin` are Dell factory defaults documented in the README, not secrets.

## Git and contribution flow

- Public GitHub repo, default branch `master`. Work on a branch and open a pull request against `master`.
  Do not push directly to `master`: a push triggers the image build and updates what the LXC installer downloads.
- Never commit credentials, iDRAC/host addresses, `.env` files or real hostnames. Use placeholders such as
  `<idrac-ip>` in docs and examples.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
