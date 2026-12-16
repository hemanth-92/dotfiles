# Fedora setup - Umbriel / Niri + Noctalia

## Install

### 1. Install Fedora

In the Fedora Everything installer, choose **Fedora Custom Operating System** with these add-ons:

- Common NetworkManager Submodules
- Standard
- Sound and Video

After installing, log in to your user account.

### 2. Update and install essentials

```bash
sudo dnf upgrade --refresh
sudo dnf install pipewire wireplumber pipewire-pulseaudio xdg-desktop-portal polkit \
  xorg-x11-server-Xwayland sound-theme-freedesktop google-noto-sans-fonts google-noto-emoji-fonts
```

### 3. Add repos

Terra (Umbriel, Noctalia, Luciole):

```bash
sudo dnf install --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release terra-gpg-keys
```

RPM Fusion, free and nonfree (codecs, drivers):

```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1
```

COPR:

```bash
sudo dnf copr enable g3tchoo/prismlauncher
sudo dnf copr enable imput/helium
sudo dnf copr enable lionheartp/Hyprland
sudo dnf copr enable peterwu/rendezvous
sudo dnf copr enable scottames/ghostty
sudo dnf copr enable yalter/niri
sudo dnf copr enable lemmy/favorites
```

### 4. Install packages

```bash
sudo dnf install umbriel niri noctalia noctalia-greeter greetd luciole ghostty neovim \
  helium-bin prismlauncher firefox adw-gtk3 nwg-look nautilus btop eza zoxide discord foliate zed \
  tealdeer fastfetch bat
```

### 5. Configure Umbriel

```bash
mkdir -p ~/.config/umbriel
cp /usr/share/umbriel/config.toml ~/.config/umbriel/config.toml
nano ~/.config/umbriel/config.toml
```

Set the autostart line:

```toml
autostart = ["noctalia", "ghostty"]
```

Check the config:

```bash
umbriel config validate
```

### 6. Login screen (greetd + Noctalia Greeter)

```bash
# point greetd at the Noctalia Greeter session (check the path with: command -v noctalia-greeter-session)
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
```

If the greeter doesn't start: `systemctl status greetd` and `journalctl -b -u greetd`.

### 7. Wi-Fi (Intel)

```bash
sudo dnf install NetworkManager-wifi iwlwifi-dvm-firmware iwlwifi-mvm-firmware
sudo reboot
```

## Troubleshoot

### 1. Audio not working

**Problem:** Intel 500 Series HD Audio was using the wrong DSP driver.

**Fix:**

```bash
echo 'options snd-intel-dspcfg dsp_driver=3' | sudo tee /etc/modprobe.d/intel-audio.conf
sudo reboot
```

### 2. Touchpad two-finger scroll not working (cursor still moves)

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

## References

- Noctalia docs (Umbriel, Noctalia, Greeter, Luciole): https://docs.noctalia.dev/
- Terra: https://docs.terrapkg.com/usage/installing/
- RPM Fusion: https://rpmfusion.org/Configuration/
