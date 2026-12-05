# Fedora - Niri (Noctalia) / Umbriel

## Install

### 1. Enable COPR repos

```bash
sudo dnf copr enable g3tchoo/prismlauncher
sudo dnf copr enable imput/helium
sudo dnf copr enable lionheartp/Hyprland
sudo dnf copr enable peterwu/rendezvous
sudo dnf copr enable scottames/ghostty
sudo dnf copr enable yalter/niri
sudo dnf copr enable lemmy/favorites
```

### 2. Install packages

```bash
sudo dnf install niri noctalia noctalia-greeter ghostty neovim helium-bin prismlauncher firefox adw-gtk3 nwg-look nautilus btop eza zoxide discord foliate zed tealdeer fastfetch bat luciole-git

```

### 3. Umbriel (Terra repo)

```bash
sudo dnf install dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://terra.fyralabs.com/terra.repo
sudo dnf install umbriel-nightly
```

## Troubleshoot

### 1. Wi-Fi not detected

**Problem:** Intel Wi-Fi hardware was detected but the required firmware was missing.

**Fix:**

```bash
sudo dnf install iwlwifi-dvm-firmware iwlwifi-mvm-firmware
sudo reboot
```

### 2. Audio not working

**Problem:** Intel 500 Series HD Audio was using the wrong DSP driver.

**Fix:**

```bash
echo 'options snd-intel-dspcfg dsp_driver=3' | sudo tee /etc/modprobe.d/intel-audio.conf
sudo reboot
```

### 3. Greeter not working

**Problem:** `greetd` and Noctalia Greeter were not correctly integrated into the graphical login flow.

**Fix:**

```bash
# point greetd at the Noctalia Greeter session
sudo cp /etc/greetd/config.toml /etc/greetd/config.toml.bak
sudo tee /etc/greetd/config.toml <<'CONF'
[terminal]
vt = 1

[default_session]
command = "/usr/bin/noctalia-greeter-session"
user = "greetd"
CONF

# make greetd the display manager and boot into the graphical target
sudo systemctl enable greetd --force
sudo systemctl set-default graphical.target
sudo reboot
```

Check: `systemctl status greetd` and `journalctl -b -u greetd`.

### 4. Touchpad two-finger scroll not working (cursor still moves)

**Problem:** The Synaptics I2C touchpad (`MSFT0004:00 06CB:CD98`) got stuck in legacy mouse fallback mode, so input arrived on its "Mouse" node as plain pointer motion instead of the multitouch "Touchpad" node. The kernel log showed `i2c_hid_get_input: incomplete report` errors.

**Fix** (not persistent; re-run if it breaks again after a reboot):

```bash
sudo modprobe -r i2c_hid_acpi && sudo modprobe i2c_hid_acpi
```

Check: run `timeout -s INT 20 libinput debug-events | awk '{print $1, $2}' | sort | uniq -c` and scroll with two fingers; `POINTER_SCROLL_FINGER` should appear on the "Touchpad" node.

## Setups

1. setup gtk/qt - https://docs.noctalia.dev/v5/templates/official/gtk-qt/
2. Install vscode/antigravity/cursor as per docs
3. https://kskroyal.com/things-to-do-after-installing-fedora-44/
4. obsidian - flatpak
5. https://techhut.tv/fedora-44-post-install-guide
6. curl -fsSL https://christitus.com/linux | sh
7. wallpaper repos
   - Catppuccin Mocha - https://github.com/orangci/walls-catppuccin-mocha
   - Kanagawa - https://github.com/Gurjaka/Kanagawa-Wallpapers (archived; active on https://codeberg.org/juna-lab/Kanagawa-Wallpapers)
   - Nord - https://github.com/linuxdotexe/nordic-wallpapers
8. Symlink - Niri,ghostty,helix
