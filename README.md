# Fedora Laptop

Repeatable workstation setup with rolling user tools for **Fedora Silverblue 44 or newer**. GDM
starts the login session, Niri provides the Wayland compositor, and Noctalia
supplies the desktop shell.

## Layer model

```text
Base image (assumed, never layered)
  GNOME/GDM, Firefox, git, openssh, toolbox, podman, flatpak,
  fontconfig, portals, PipeWire, NetworkManager, nautilus.

Host rpm-ostree (one transaction, one reboot)
  niri, noctalia, ghostty, keyd, wtype, gcc, make, wl-clipboard,
  tailscale, openssh-server, podman-compose, oo7-daemon, oo7-portal,
  pam_oo7, brave-origin, emacs-pgtk. Podman is provided by the base.
  Declared in manifests/host-packages.yaml.

User-local Mise (rolling latest, survives rebases)
  herdr, yazi, neovim, tmux, fzf, bat, eza,
  zoxide, gh, jj, opencode, ripgrep, tree-sitter,
  starship, node, lazygit, prettierd, fd, go, uv, ansible, fastfetch.
  Declared in mise.toml (no lockfile by design). Dotfiles via `mise bootstrap dotfiles`.
  Linked as the global Mise config, so tools resolve in every directory.
  Go stays global; other project language runtimes stay per-project.

Toolbx (project runtimes)
  dev container, minimal DNF (gcc, make,
  wl-clipboard for Neovim builds/clipboard, and mpg123). In interactive `dev`
  shells, the `podman` alias forwards to host Podman with
  `flatpak-spawn --host podman`.
  The same rolling Mise CLI tools are available inside the container. Starship
  is global (host and Toolbx) and shows a `⬢ [dev]` marker inside containers
  via its `container` module.

Flatpak (system-wide)
  Flathub is configured system-wide; applications can be declared in
  manifests/flatpaks.yaml, which currently contains no enabled applications.
  Brave Origin is layered from Brave's vendor repo, set as the default
  browser, and backs the Niri shortcut; Firefox remains in the base image.
```

Neovim's configuration is kept in the independent kickstart.nvim
repository and follows its `master` branch. It is managed natively by
Mise: `[bootstrap.repos]` in `mise.toml` clones it to
`~/.local/share/fedora-laptop/sources/nvim`, and the `[dotfiles]`
`~/.config/nvim` entry links at it. The dotfiles phase runs
`mise bootstrap repos apply/update` (dirty checkouts are skipped, never
discarded) before applying links, so reruns follow the branch tip
without touching local edits.

Doom Emacs runs on the layered `emacs-pgtk` (Wayland-native) build. Mise clones
Doom itself to `~/.config/emacs` (shallow, from `doomemacs/core`) and the
private configuration from the `doom_emacs_dotfiles` repository (`main`) to
`~/.local/share/fedora-laptop/sources/doom`, linked as `~/.config/doom`. The
playbook updates only the configuration; update Doom itself with
`doom upgrade`, never a bare `git pull`. Doom's modules come from a git
submodule (`sources/doom+`, `doomemacs/modules`), so the `emacs` tag runs
`doom install --no-env`, which initializes it and then syncs. It runs only
when `init.el` or `packages.el` changed, Emacs was updated, or the submodule
is missing or moved (recorded in `~/.local/state/fedora-laptop/doom-sync.key`). `~/.config/emacs/bin` is on
`PATH`; run `doom doctor` to find tools that enabled modules still need.

Third-party host repositories are declared in `manifests/repositories.yaml`:
the Ghostty and keyd COPRs and the official Tailscale vendor repository. COPRs
are package-scoped (`includepkgs`) with package GPG checking enabled. The
playbook manages the COPR definitions and downloads the vendor definition; it
does not independently pin or verify signing-key fingerprints.

## Install

See [Installation steps](installation_steps.md) for the commands and
prerequisites. The setup is intended for a fresh account. Review the playbooks,
manifests, and dotfiles before applying them. From the repository root,
`mise run check-pre`, `deploy-pre`, `check-post` and `deploy-post` wrap the
playbooks; arguments after `--` go to `ansible-playbook`.

1. The retained Mise bootstrap installs Mise and the tools in `mise.toml`;
   install the Ansible collection requirements afterward.
2. `deployments/pre-deployment-playbook.yaml` configures repositories and layers
   host packages. If it stages an rpm-ostree deployment, it stops with a
   failure on purpose: reboot manually, then continue.
3. `deployments/post-deployment-playbook.yaml` configures the system, dotfiles,
   Toolbx, and declared Flatpaks. It also refuses to continue while an rpm-ostree
   deployment is pending or a host package from the manifest is missing.
   Both playbooks first check for Fedora Silverblue 44 or newer, run on the host
   (not in Toolbx) as a normal user.

The post-deployment playbook is interactive and uses privileged operations.
Existing regular shell files are moved to `~/.local/state/fedora-laptop/backups/`
before Mise applies dotfiles; any other conflicting file stops the run.
Firewall changes and enabling Tailscale SSH may interrupt remote sessions.
Ansible check mode is only a partial preview: some command-driven phases are
skipped and package installation cannot be fully validated in check mode.

The post-deployment playbook imports one tagged file per area from
`deployments/tasks/`: `keyd`, `wifi`, `battery`, `network` (SSH, Tailscale,
firewall), `secrets`, `fonts`, `user` (terminfo, Mise repos and dotfiles, Niri
stubs, Yazi), `emacs` (Doom sync), `toolbox` and `apps` (Flatpaks, default browser). The preflight
checks are tagged `always` and run with any selection, as does the final
`summary` (read-only checks that list only the manual steps still open:
battery thresholds inactive, GitHub CLI or Tailscale not signed in). Add `--tags battery` to
rerun one area, or `--skip-tags keyd,network` to leave areas and their prompts
out; `--list-tags` shows them all.

## Dotfiles and machine-specific settings

Mise manages the user dotfiles declared in `mise.toml`. The post-deployment
playbook creates the Niri `local.kdl` and `touchpad.kdl` stubs if absent and
does not overwrite existing versions. `local.kdl` can be edited later for
machine-specific display settings; the touchpad utility manages its own stub.

The playbook prompts for trusted network UUIDs rather than loading them from
`profiles/laptop/profile.env`. It does not link that optional profile or set up
the old RDP shortcut.

## Firewall zones

Firewalld defaults to `public`. During post-deployment, the user can enter
trusted NetworkManager profile UUIDs; those Wi-Fi and Ethernet profiles use
`FedoraWorkstation`. Other saved Wi-Fi, Ethernet, and non-Tailscale tunnel
profiles use `public`. The Tailscale NetworkManager profile is left untouched.
Zone changes apply when a connection activates, so reconnection may be needed.
Trusted choices are prompted for on each run: an empty response means no
profiles are trusted and can change earlier assignments.

`FedoraWorkstation` is intentionally permissive for networks you trust: this
system's zone allows SSH and broad high-numbered TCP/UDP ports. The firewalld
`trusted` zone is not assigned to Tailscale; Tailscale's own network and SSH
policies control tailnet access. The `public` zone does not allow SSH or those
broad port ranges.

Zone assignments attach to NetworkManager profile UUIDs, not to a router's
identity. In particular, trusting the generic `Wired connection 1` profile
trusts it wherever that profile is used. Only list profiles for networks you
own and trust.

The post-deployment playbook backs up the managed shell files (`.bashrc`,
`.bash_profile`, `.bash_aliases`, `.bash_functions`, `.inputrc`) when they are
regular files, then applies Mise dotfiles without `--force`. Mise refuses the
whole apply when any other target conflicts, so nothing is half-linked; move
the listed file aside and rerun. Check mode shows a `--dry-run` preview.
Niri output names are hardware data: inspect them with
`niri msg outputs` in a Niri session and keep machine-specific rules in `local.kdl`.

Global Mise tools are intentionally rolling. Go is installed globally;
other project language runtimes are not installed by this laptop
profile; declare them in each project instead:

```sh
cd /path/to/project
mise use python@3.13
```

## Updates

This setup provides explicit update commands rather than configuring GNOME
Software. The GNOME Software application may still be present in the base image.
Two streams are covered; everything else stays manual:

- OS deployment (`rpm-ostree`, base plus host layers).
- System Flatpaks.

The update-check timer files are included in the dotfiles, but the Ansible
playbook does not enable the timer. `Super+Alt+U` or `fedora-update` stages
an OS deployment (which takes effect on reboot) and updates system Flatpaks.
Deliberately out of scope: Mise tools
(`mise upgrade` when you choose), the toolbox userland (`dnf upgrade`
inside `dev`), firmware (`fwupdmgr`), and Neovim/Mason packages.

## Remote development over Tailscale SSH

SSH sessions land on the host and authenticate through Tailscale identity,
so no SSH keys are needed on clients. Tailscale SSH sessions skip
`pam_systemd`, leaving `XDG_RUNTIME_DIR` unset; without it rootless
Podman/Toolbox fails. The managed `.bashrc` repairs this automatically
(before the non-interactive early return), so
`toolbox enter dev` works from any Tailscale SSH shell.

The Bash functions mirror the desktop workflow: `herdev` runs the default
Herdr session inside the `dev` Toolbx, while `adm` attaches to the separate
named `admin` session on the host.

## Verification and recovery

The playbooks report their individual task results; there is no separate
automated verification phase. Check the desktop, networking, Toolbx, and other
features you rely on after installation. Inspect deployments with
`rpm-ostree status`.

If a deployment fails, select the previous entry at boot or run
`rpm-ostree rollback` and reboot. Rollback reverts `/usr` only; `/etc/keyd`,
repo files, and home symlinks must be reverted separately.

The `keyd` package is included in the host package layer. Post-deployment
configures and enables the remap, prompting for a keyboard ID. An empty answer
applies it to all keyboards. The remap swaps Left Alt/Meta and turns held Left
Control into a Shift+Meta layer (not Control). Keep a second input ready.

keyd recovery drill (an invalid map can break typing):

1. Switch to a TTY (`Ctrl+Alt+F3`) or boot the previous deployment.
2. `sudo systemctl stop keyd`
3. Repair or remove `/etc/keyd/default.conf`.
4. `sudo systemctl restart keyd` (or leave it stopped).
5. Note: `rpm-ostree rollback` does NOT revert `/etc/keyd` — fix it by hand.

The playbook enables `sshd`, `tailscaled`, and the Tailscale SSH preference,
but does not authenticate the machine to a tailnet. Complete authentication
manually and ensure the tailnet policy allows the desired SSH access. Podman
is rootless and daemonless; it is provided by the
Silverblue base and does not need a system service. The host package layer adds
`podman-compose` as Podman's Compose provider. In interactive `dev` shells, the
`podman` alias uses `flatpak-spawn --host podman`, so commands run as your host
user against host Podman's storage and networking. No Docker daemon, Docker
group, or socket forwarding is configured.

Dockerfiles and common Compose projects generally work with Podman; validate
projects using Docker-specific behavior or advanced BuildKit features. Docker
container/image/volume state is not migrated into Podman's separate storage.
Setup only installs the packages declared by this repository; it does not
remove Docker packages, data, or repository files that may already exist.

The playbook checks that firewalld is active before configuring its zones. It
does not manage the NetworkManager, firewalld, fstrim, or power-profile service
states. It manages keyd, SSH/Tailscale services, the network-zone policy, and
the Wi-Fi powersave configuration.

WiFi power save is unconditionally disabled via
`system/NetworkManager/wifi-powersave.conf` (`wifi.powersave = 2`): the
Fedora default parks the radio and adds wake-up latency spikes that power
profiles (Noctalia/tuned) do not govern. Battery cost is negligible. The
setting takes effect on NetworkManager restart or reboot.

## Optional battery charge thresholds (75/80)

The post-deployment playbook offers an opt-in configuration designed for the
ThinkPad E14 Gen 5. It may affect other supported batteries; skip it unless it
is appropriate for the machine. The reference laptop uses `BAT0` and applies
the cap through UPower and Noctalia. The hardware database rule is broad, while
the service specifically checks for a `BAT0` threshold interface; opting in does
not guarantee that another machine supports the cap:

- Source: `system/udev/61-battery-local.hwdb` (`CHARGE_LIMIT=75,80`,
  Lenovo conservation behavior: resume below 75%, stop at 80%).
- Installed to `/etc/udev/hwdb.d/61-battery-local.hwdb` by the playbook,
  followed by `systemd-hwdb update`,
  a `power_supply` trigger, and a `upower` restart.
- Re-applied at boot by `battery-thresholds.service`
  (`system/systemd/battery-thresholds.service` +
  `/usr/local/bin/battery-thresholds-apply`): the EC resets sysfs to
  95/100 on every boot and UPower does not rewrite the start threshold
  on its own, so without the unit the cap silently stops working after
  a reboot. The helper only writes when the UPower toggle is on, so
  travel mode is respected; it refreshes UPower afterwards so the
  Noctalia Power tab stops showing the stale start value.
- Effective only when Noctalia `Control Center > Power > Use charge
  thresholds` is ON (UPower `EnableChargeThreshold`). The toggle persists
  across reboot; the hwdb file makes reinstalls deterministic.
- On the supported reference hardware, inspect the `BAT0` charge-control
  thresholds and UPower state to confirm the cap. Travel mode can legitimately
  leave different values.
- Above 80% after enabling will not drain on its own: unplug to ~75%
  once, replug, and it holds at 80% from then on.
- Enabling alone does not apply the cap on the reference hardware (verified
  with UPower 1.91.5). After each boot the EC reports `95/100`; UPower takes
  live sysfs values strictly between 0 and 100 over `CHARGE_LIMIT`, so it
  pairs start `95` with the hwdb end `80`. Enabling writes that `95/80` pair,
  the EC rejects the end value (`start > end`), and UPower still reports
  success because it only errors when both writes fail. After enabling, run
  `sudo systemctl restart battery-thresholds.service` (or reboot): the
  service writes 75/80 from `CHARGE_LIMIT` and restarts UPower. Manual
  equivalent:
  `echo 75 | sudo tee /sys/class/power_supply/BAT0/charge_control_start_threshold`
  `echo 80 | sudo tee /sys/class/power_supply/BAT0/charge_control_end_threshold`
  `sudo systemctl restart upower`
  See step 5 of `installation_steps.md` for the full enable and verification
  procedure.

Travel day (charge to 100%): turn the Noctalia toggle OFF the night
before, charge on AC to full, travel, then turn it back ON when docked
and run `sudo systemctl restart battery-thresholds.service` (or reboot).
UPower remembers OFF across reboot, so re-enabling is a deliberate step.

## Upstream workarounds

Local fixes for upstream behavior. Revisit each one after GDM, Niri, or
Plymouth updates, and remove it once upstream handles the case.

### Niri registers its display with GDM (autologin)

- **Symptom:** with GDM automatic login into Niri, the boot log flashes about
  10 seconds after login and a GDM login screen replaces the session.
  Entering the password returns to the original session.
- **Cause:** Niri's session file does not set `X-GDM-SessionRegisters`, so
  `gdm-wayland-session --handle-registration` registers the session
  immediately and schedules `RegisterDisplay` for 10 seconds later.
  Registering the session also starts GDM's own 10-second Plymouth fallback
  (`plymouth_quit_timeout_cb` in `daemon/gdm-manager.c`), which fires first
  and runs a plain `plymouth quit` without `--retain-splash`. fbcon takes over
  `tty1`, and GDM sees its initial VT active and empty and starts a login
  screen there. GNOME Shell avoids this by calling `RegisterDisplay` itself,
  so GDM quits Plymouth with `--retain-splash` and cancels the fallback timer.
- **Workaround:** `dotfiles/niri/.config/niri/config.kdl` has a
  `spawn-at-startup` line that calls `RegisterDisplay` on
  `org.gnome.DisplayManager` over the system bus as soon as Niri starts.
  It was added in commit `9745c3c`.
- **Verified on:** Fedora Silverblue 45 with `gdm-51.2-1.fc45`,
  `niri-26.04-3.fc45`, and `plymouth-26.134.222-6.fc45`. With the
  workaround, Plymouth quits within about a second of login instead of 10
  seconds.
- **Upstream status:** no Niri or GDM issue has been filed yet. Link it here
  once one exists.
- **Remove when:** Niri's session file (`niri.desktop`) declares
  `X-GDM-SessionRegisters=true` and Niri or `niri-session` calls
  `RegisterDisplay`, or GDM stops running the plain Plymouth quit before a
  session's display registration.
- **Test removal:** comment out the line, reboot with automatic login, and
  check `journalctl -b`. The workaround is no longer needed if there is no
  `fbcon: Taking over console`, no `New session 'c1' of user 'gdm-greeter'`,
  and `plymouth-quit-wait.service` finishes within a few seconds of the
  `gdm-autologin` session opening.

### Battery thresholds re-applied at boot (UPower)

- **Symptom:** after a reboot with charge thresholds enabled, BAT0 reads
  `95/100` while UPower reports thresholds enabled with a `95/80` pair.
- **Cause:** the EC resets sysfs to `95/100` on every boot. When UPower
  starts, it lets live sysfs values strictly between 0 and 100 override the
  hwdb `CHARGE_LIMIT` (`up_device_supply_battery_get_charge_control_limits`
  in `src/linux/up-device-supply-battery.c`), so it pairs start `95` with
  end `80`. Writing that pair fails for the end value (`start > end`), but
  `up_device_supply_battery_set_battery_charge_thresholds` reports an error
  only when both writes fail, so UPower reports success.
- **Workaround:** `battery-thresholds.service` runs
  `/usr/local/bin/battery-thresholds-apply` after UPower starts. When
  `/var/lib/upower/charging-threshold-status` is `1`, it writes 75/80 from
  `CHARGE_LIMIT` directly to sysfs, then restarts UPower so it reads the
  corrected values. Sources are in `system/battery/` and `system/systemd/`.
- **Verified on:** Fedora Silverblue 45 with `upower-1.91.5-1.fc45`.
- **Upstream status:** no UPower issue has been filed yet. Link it here once
  one exists.
- **Remove when:** UPower prefers `CHARGE_LIMIT` over the EC's boot-time
  values when thresholds are enabled, or reports an error when either write
  fails.
- **Test removal:** disable `battery-thresholds.service`, reboot with
  thresholds enabled, and check that BAT0 reads `75` and `80`. Re-enable the
  service if it reads `95/100`.

## Security boundaries

The playbooks use privilege escalation for system configuration. Review
commands, systemd units, and `/etc` changes before execution. The setup does
not reboot automatically or store Tailscale credentials.
