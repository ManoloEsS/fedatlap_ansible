# Installation steps

Run these steps as your regular user from the root of this repository on the
Fedora Silverblue workstation. The Mise bootstrap requires network access and
installs the tools declared in `mise.toml` and the Ansible collections declared
in `deployments/requirements.yml` into the ignored `.ansible/collections/`
directory in this checkout.

1. Install Mise and the declared tools:

   ```sh
   bash scripts/bootstrap-mise.sh
   ```

2. From the repository root, run the pre-deployment playbook. Ansible will
   prompt for your sudo password:

   ```sh
   "$HOME/.local/bin/mise" run deploy-pre
   ```

   `mise run check-pre` previews it in check mode first.

3. If the playbook staged a deployment, it stops with a failed
   "Stop for the required reboot" task on purpose. Reboot, then continue. Both
   playbooks also refuse to run inside Toolbx or on anything other than Fedora
   Silverblue 44 or newer.

4. Run the post-deployment playbook from the repository root:

   ```sh
   "$HOME/.local/bin/mise" run deploy-post
   ```

   `mise run check-post` previews it in check mode. Arguments after `--` go to
   `ansible-playbook`, for example `mise run deploy-post -- --tags battery`.
   The first run clones Doom Emacs and runs `doom sync`, which downloads and
   compiles every package and takes several minutes. Afterwards, run
   `doom doctor` and update Doom itself with `doom upgrade`.
   The run ends with "Report remaining manual steps", which lists only what is
   still open (step 5 below, `gh auth login`, `sudo tailscale up`) or
   says that nothing is left.

   The playbook prompts for a keyd keyboard ID, optional battery threshold
   setup (which needs a manual enable afterwards; see step 5), and trusted
   network UUIDs. An empty keyd response applies the remap
   to all keyboards. Existing regular shell files (such as Fedora's default
   `.bashrc`) are moved to `~/.local/state/fedora-laptop/backups/` before Mise
   applies dotfiles; any other conflicting file stops the run for manual
   review. Firewall changes may interrupt an SSH
   connection. The playbook completed on one target; a fully fresh installation
   has not yet been validated end-to-end.

5. If you opted into battery thresholds in step 4, enable them. The playbook
   installs the 75/80 limits and the boot service, but the cap stays inactive
   until UPower's charge threshold is enabled. Run these commands on the host,
   not inside a toolbox, where `busctl`, `systemctl`, and `journalctl` are
   unavailable:

   ```sh
   busctl call org.freedesktop.UPower /org/freedesktop/UPower/devices/battery_BAT0 org.freedesktop.UPower.Device EnableChargeThreshold b true
   sudo systemctl restart battery-thresholds.service
   ```

   The Noctalia `Control Center > Power > Use charge thresholds` toggle
   changes the same setting as the first command. Use one or the other, and
   check the toggle's current state before clicking it. Enabling alone is not
   enough: the battery firmware resets the thresholds to 95/100 on every boot,
   and UPower then applies an invalid 95/80 pair while still reporting
   success. Restarting the service writes 75/80 directly; it also runs at every
   boot and does nothing while thresholds are disabled.

   Confirm that the state file contains `1`, the sysfs thresholds read `75` and
   `80`, and the service logged `battery thresholds applied: BAT0 start=75 end=80`:

   ```sh
   sudo cat /var/lib/upower/charging-threshold-status; echo
   cat /sys/class/power_supply/BAT0/charge_control_{start,end}_threshold
   journalctl -b -u battery-thresholds --no-pager
   ```

   Trust the sysfs values over UPower's enabled state. Reboot once and repeat
   the checks. A battery already above 80% does not drain while on AC; unplug
   it below 75% once. See the README battery section for travel mode.

6. Optional: enable automatic login after confirming that Niri is selected and
   works at the GDM login screen. Edit `/etc/gdm/custom.conf` with administrator
   privileges and set `AutomaticLoginEnable=True` and `AutomaticLogin` to your
   username under the existing `[daemon]` section. Avoid duplicate settings or
   duplicate `[daemon]` sections, then reboot to test.

   With Niri, automatic login depends on the `RegisterDisplay` call in
   `dotfiles/niri/.config/niri/config.kdl`. Niri does not register with GDM
   itself, so without that line GDM's fallback quits the boot splash about 10
   seconds after login, the boot log flashes, and a GDM login screen replaces
   the session. After rebooting, the boot journal (`journalctl -b`) should not
   contain `fbcon: Taking over console` or a `gdm-greeter` session.

   Automatic login permits physical access to your account without a login
   password and may leave the login keyring locked until separately unlocked.
