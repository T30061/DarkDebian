# Debian Dark macOS GNOME Setup

Complete guide and automated setup script to transform Debian into a clean, rounded, dark macOS-style desktop using **GNOME**, **WhiteSur-Dark**, **Dash to Dock**, and **Blur my Shell**.

---

## Quick Run via GitHub Raw

Once you upload `setup-dark-macos.sh` to your GitHub repository, you can pull and run it directly at home with:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/<YOUR_USERNAME>/<YOUR_REPO>/main/setup-dark-macos.sh)
```

*(Replace `<YOUR_USERNAME>` and `<YOUR_REPO>` with your actual GitHub username and repository name.)*

---

## Automated Setup Script (`setup-dark-macos.sh`)

Save the script below as `setup-dark-macos.sh` in your GitHub repository:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. Installing GNOME Core & Customization Dependencies ==="
sudo apt update
sudo apt install -y \
  gnome-shell \
  gnome-session \
  gnome-tweaks \
  gnome-shell-extension-manager \
  papirus-icon-theme \
  git \
  sassc \
  libglib2.0-dev-bin \
  libxml2-utils \
  curl \
  unzip

WORKDIR="$HOME/.cache/debian-dark-macos-setup"
mkdir -p "$WORKDIR"

echo "=== 2. Installing WhiteSur Dark GTK & Shell Theme ==="
if [ -d "$WORKDIR/WhiteSur-gtk-theme" ]; then
  git -C "$WORKDIR/WhiteSur-gtk-theme" pull
else
  git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1 "$WORKDIR/WhiteSur-gtk-theme"
fi
"$WORKDIR/WhiteSur-gtk-theme/install.sh" -c Dark -l

echo "=== 3. Installing WhiteSur Dark Icon Theme ==="
if [ -d "$WORKDIR/WhiteSur-icon-theme" ]; then
  git -C "$WORKDIR/WhiteSur-icon-theme" pull
else
  git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git --depth=1 "$WORKDIR/WhiteSur-icon-theme"
fi
"$WORKDIR/WhiteSur-icon-theme/install.sh" -b

echo "=== 4. Installing WhiteSur Dynamic Wallpapers ==="
if [ -d "$WORKDIR/WhiteSur-wallpapers" ]; then
  git -C "$WORKDIR/WhiteSur-wallpapers" pull
else
  git clone https://github.com/vinceliuice/WhiteSur-wallpapers.git --depth=1 "$WORKDIR/WhiteSur-wallpapers"
fi
"$WORKDIR/WhiteSur-wallpapers/install-gnome-backgrounds.sh"

echo "=== 5. Applying Dark Mode, Theme & macOS Window Buttons ==="
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark' || true
gsettings set org.gnome.desktop.interface gtk-theme 'WhiteSur-Dark' || true
gsettings set org.gnome.desktop.interface icon-theme 'WhiteSur-dark' || true
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:' || true

echo "=== Setup Complete! ==="
echo "Next steps:"
echo "1. Log out and select 'GNOME' (Wayland) on the login screen."
echo "2. Open 'Extension Manager' -> Browse and install:"
echo "   - Dash to Dock"
echo "   - Blur my Shell"
echo "   - User Themes"
echo "   - Rounded Window Corners"
echo "   - Logo Menu"
echo "3. Open 'Tweaks' -> Appearance -> set Shell to 'WhiteSur-Dark'."
```

---

## Post-Install GUI Tweaks (After Logging Into GNOME)

1. **Switch Session at Login:**
   - Log out (or reboot), click the gear/session icon in the bottom-right corner of the login screen, and select **GNOME**.
2. **Install GNOME Extensions:**
   - Open **Extension Manager** -> **Browse** tab and install:
     - **Dash to Dock** (floating bottom dock)
     - **Blur my Shell** (frosted dark glass effect)
     - **User Themes** (enables WhiteSur-Dark top bar)
     - **Rounded Window Corners** (rounds off non-GTK4 apps like Firefox/VS Code)
     - **Logo Menu** (replaces "Activities" with an Apple or Debian icon)
3. **Apply Shell Theme in GNOME Tweaks:**
   - Open **Tweaks** -> **Appearance** -> set **Shell** to `WhiteSur-Dark` (GTK theme, icons, and left-side macOS window buttons are already applied by the script).
4. **Configure Dark Glass Dock & Blur:**
   - **Dash to Dock:** Set position to **Bottom**, turn off **Panel mode**, enable **Intelligent autohide**, and under **Appearance** set custom color `#1e1e1e` at ~65–75% opacity.
   - **Blur my Shell:** Under **Panel** and **Dash**, set style to **Dark** (brightness ~`0.45`, sigma ~`30`).
5. **Select Dark macOS Wallpaper:**
   - Open **Settings** -> **Appearance** and pick one of the newly installed WhiteSur dark wallpapers.
