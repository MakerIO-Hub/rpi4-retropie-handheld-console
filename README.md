# Raspberry Pi 4 (8GB) & Waveshare 4.3" DSI Display — RetroPie Setup and Configuration Guide

This document provides a step-by-step guide to building a stable, full-screen, volume-controlled **RetroPie** retro gaming console on **Raspberry Pi OS (64-bit) Desktop** using a **Raspberry Pi 4 (8GB)**, a **Waveshare 4.3-inch DSI touchscreen**, a **MAX98357A I2S amplifier module**, and any Bluetooth-enabled gamepad.

---

## Table of Contents

- [1. Operating System Installation (Raspberry Pi OS 64-bit)](#1-operating-system-installation-raspberry-pi-os-64-bit)
- [2. Switching the Display Server to X11 (RetroPie Compatibility)](#2-switching-the-display-server-to-x11-retropie-compatibility)
- [3. Disabling the On-Screen Touch Keyboard](#3-disabling-the-on-screen-touch-keyboard)
- [4. System Update and Installing Dependencies](#4-system-update-and-installing-dependencies)
- [5. Installing RetroPie and EmulationStation](#5-installing-retropie-and-emulationstation)
- [6. Testing EmulationStation Launch](#6-testing-emulationstation-launch)
- [7. Creating a Desktop Shortcut & Disabling Confirmation Prompts](#7-creating-a-desktop-shortcut--disabling-confirmation-prompts)
- [8. Pairing a Bluetooth Gamepad](#8-pairing-a-bluetooth-gamepad)
- [9. RetroArch X11 Video Driver & Full-Screen Configuration](#9-retroarch-x11-video-driver--full-screen-configuration)
- [10. Binding EmulationStation Launchers Directly to RetroArch](#10-binding-emulationstation-launchers-directly-to-retroarch)
- [11. Uploading ROMs via SFTP (FileZilla) & Testing](#11-uploading-roms-via-sftp-filezilla--testing)
- [12. Automatic Display Switching Between Micro-HDMI (TV) and Waveshare 4.3" DSI](#12-automatic-display-switching-between-micro-hdmi-tv-and-waveshare-43-dsi)
- [13. MAX98357A I2S Amplifier Setup, PipeWire-ALSA & RetroArch Audio Configuration](#13-max98357a-i2s-amplifier-setup-pipewire-alsa--retroarch-audio-configuration)
  - [13.1. Physical Pin & GPIO Wiring](#131-physical-pin--gpio-wiring)
  - [13.2. Kernel & I2S Overlay Configuration (`/boot/firmware/config.txt`)](#132-kernel--i2s-overlay-configuration-bootfirmwareconfigtxt)
  - [13.3. Installing `pipewire-alsa` (EmulationStation SYSTEM VOLUME Control)](#133-installing-pipewire-alsa-emulationstation-system-volume-control)
  - [13.4. Setting the RetroArch Audio Driver to `sdl2`](#134-setting-the-retroarch-audio-driver-to-sdl2)
  - [13.5. Automatic Audio Output Switching Between TV (HDMI) and MAX98357A](#135-automatic-audio-output-switching-between-tv-hdmi-and-max98357a)

---

## Follow the complete Raspberry Pi 4 Retro Game Console project:


- 📺 **Part 1 – Watch the full video: [I Built a Hybrid Raspberry Pi 4 Retro Gaming Console! (Handheld + TV!)
](https://youtu.be/Y1UqzVt5Uwc)
- 📺 **Part 2 – Watch the full video: [ Gaming Launcher for Raspberry Pi 4 Gaming Console!](https://youtu.be/kQhRaIKeTs0)
  
---

### **PCB Design & Manufacturing**

If you have a schematic but want to speed up the process of generating PCB files, you can try [JLCPCB Layout Service](https://jlcpcb.com/?from=MakerIO).

Their professional engineers can turn your schematic into manufacturing-ready PCB files in as little as 3 working days. You can then use the completed PCB files to directly place an order for PCB fabrication or PCBA on JLCPCB.

If you'd like to give this service a try, why not claim a \$90 Layout Service coupon first: [Claim your \$90 Coupon Center](https://jlcpcb.com/coupon-center?from=MakerIO_couponcenter)

---

---

### **PCB Design & Manufacturing**

If you have a schematic but want to speed up the process of generating PCB files, you can try [PCB Layout Service](https://design.jlcpcb.com/?from=maker_io).

Their professional engineers can turn your schematic into manufacturing-ready PCB files in as little as 3 working days. You can then use the completed PCB files to directly place an order for PCB fabrication or PCBA on JLCPCB.

If you'd like to give this service a try, why not claim a $90 Layout Service coupon first: [Claim your $90 Coupon Center](https://jlcpcb.com/coupon-center?from=MakerIO_couponcenter)

---


## 1. Operating System Installation (Raspberry Pi OS 64-bit)

- Using **Raspberry Pi Imager**, flash the **Raspberry Pi OS (64-bit) Desktop** (Debian Trixie-based) image onto a MicroSD card for the Raspberry Pi 4, pre-configuring your Wi-Fi and SSH credentials.
- The **Waveshare 4.3" DSI touchscreen** works natively out of the box without requiring additional display drivers.

---

## 2. Switching the Display Server to X11 (RetroPie Compatibility)

To ensure RetroPie and EmulationStation run in full-screen mode with hardware acceleration, switch the default Wayland session to **X11**:

```bash
# Menu path: 6 Advanced Options > A7 Wayland > W1 X11 > Finish > Yes (Reboot)
sudo raspi-config
```

After rebooting, verify the active session type:

```bash
# Expected output: x11
echo $XDG_SESSION_TYPE
```

> **Tip:** To boot directly to the desktop without a login prompt, enable **System Options > Boot / Auto Login > Desktop Autologin** inside `raspi-config`.

---

## 3. Disabling the On-Screen Touch Keyboard

To prevent the virtual keyboard from popping up automatically during gameplay or terminal sessions, adjust the display settings:

- Navigate to **Control Centre > Display > On-screen Keyboard** and set it to **Disabled**.

---

## 4. System Update and Installing Dependencies

Update your system packages and install the required prerequisites for the RetroPie setup script:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git lsb-release dialog unzip xmlstarlet
```

---

## 5. Installing RetroPie and EmulationStation

Clone the official `RetroPie-Setup` repository and launch the setup script:

```bash
cd ~
git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
cd RetroPie-Setup
sudo ./retropie_setup.sh
```

- Select **Basic Install** from the setup menu to install EmulationStation and the core libretro emulators.
- Under **Configuration / tools > autostart**, keep **Start Desktop** enabled so the device continues to boot into the desktop environment.

---

## 6. Testing EmulationStation Launch

Once the installation completes, test launching the frontend either locally or remotely:

**From a local terminal session:**

```bash
emulationstation
```

**From a remote (SSH / Remote Shell) session:**

```bash
DISPLAY=:0 emulationstation
```

---

## 7. Creating a Desktop Shortcut & Disabling Confirmation Prompts

Create a `.desktop` launcher so EmulationStation opens directly from the desktop with the required X11 environment variables:

```bash
cat << 'EOF' > ~/Desktop/EmulationStation.desktop
[Desktop Entry]
Name=EmulationStation
Comment=RetroPie Frontend
Exec=env -u WAYLAND_DISPLAY DISPLAY=:0 SDL_VIDEODRIVER=x11 /opt/retropie/supplementary/emulationstation/emulationstation
Icon=/opt/retropie/supplementary/emulationstation/resources/icon.png
Terminal=false
Type=Application
Categories=Game;
EOF
chmod +x ~/Desktop/EmulationStation.desktop
```

To bypass the *"Execute / Execute in Terminal"* confirmation dialog when tapping desktop icons, enable `quick_exec=1` in your file manager preferences (`~/.config/libfm/libfm.conf`).

---

## 8. Pairing a Bluetooth Gamepad

Put your Bluetooth controller into pairing mode, then register it using RetroPie's Bluetooth manager:

1. In EmulationStation, navigate to **RetroPie > Bluetooth > Register and Connect to Bluetooth Device**.
2. Select your gamepad from the discovered devices list and choose **3 NoInputNoOutput** (or the appropriate security mode supported by your controller).
3. Once paired, press **Start > Configure Input** on the main menu and map the D-Pad, analog sticks, A/B/X/Y, L/R, and Select/Start buttons.

---

## 9. RetroArch X11 Video Driver & Full-Screen Configuration

Update the global RetroArch configuration so libretro cores launch cleanly in full-screen under the X11 desktop session without black screens or resolution mismatches:

```bash
sed -i '/^video_driver/d; /^video_context_driver/d; /^video_fullscreen/d; /^video_windowed_fullscreen/d' /opt/retropie/configs/*/retroarch.cfg
printf '\nvideo_driver = "gl"\nvideo_context_driver = "x"\nvideo_fullscreen = "true"\nvideo_windowed_fullscreen = "true"\n' >> /opt/retropie/configs/all/retroarch.cfg
```

---

## 10. Binding EmulationStation Launchers Directly to RetroArch

To avoid TTY/Wayland conflicts triggered by the default `runcommand.sh` script while a desktop session is active, bind the system launch commands directly to their respective RetroArch cores:

```bash
sudo cp /etc/emulationstation/es_systems.cfg /etc/emulationstation/es_systems.cfg.bak

sudo sed -i 's|/opt/retropie/supplementary/runcommand/runcommand.sh 0 _SYS_ snes %ROM%|env -u WAYLAND_DISPLAY DISPLAY=:0 SDL_VIDEODRIVER=x11 /opt/retropie/emulators/retroarch/bin/retroarch -L /opt/retropie/libretrocores/lr-snes9x/snes9x_libretro.so --config /opt/retropie/configs/snes/retroarch.cfg %ROM%|g' /etc/emulationstation/es_systems.cfg

sudo sed -i 's|/opt/retropie/supplementary/runcommand/runcommand.sh 0 _SYS_ gba %ROM%|env -u WAYLAND_DISPLAY DISPLAY=:0 SDL_VIDEODRIVER=x11 /opt/retropie/emulators/retroarch/bin/retroarch -L /opt/retropie/libretrocores/lr-mgba/mgba_libretro.so --config /opt/retropie/configs/gba/retroarch.cfg %ROM%|g' /etc/emulationstation/es_systems.cfg
```

---

## 11. Uploading ROMs via SFTP (FileZilla) & Testing

Find your Raspberry Pi's IP address using `hostname -I`, connect via **SFTP (Port 22)** in FileZilla, and upload your ROM files into the corresponding directories:

| Platform | ROM Directory Path | Libretro Core |
| :--- | :--- | :--- |
| **Super Nintendo (SNES)** | `/home/htekin/RetroPie/roms/snes/` | `lr-snes9x` |
| **Game Boy Color (GBC)** | `/home/htekin/RetroPie/roms/gbc/` | `lr-gambatte` |
| **Game Boy Advance (GBA)** | `/home/htekin/RetroPie/roms/gba/` | `lr-mgba` |

- After transferring your files, select **Start > Quit > Restart EmulationStation** to refresh the game lists.
- Verify that games launch smoothly in full-screen on the Waveshare 4.3" DSI display with full Bluetooth controller support *(Default in-game exit hotkey: **Select + Start**)*.

---

## 12. Automatic Display Switching Between Micro-HDMI (TV) and Waveshare 4.3" DSI

Because disabling `DSI-1` live under the Raspberry Pi 4's `vc4-kms-v3d` driver while X11 is running can cause mirrored output or a black screen on external TVs, display routing is automated via the kernel boot parameter (`video=DSI-1:d`):

- A boot-time script (`/usr/local/bin/hdmi-check.sh`) and `systemd` service inspect both Micro-HDMI ports (`HDMI-A-1` and `HDMI-A-2`), safely update `cmdline.txt`, and trigger a single automatic reboot whenever the connection state changes.
- To support **hotplug switching** (plugging or unplugging the Micro-HDMI cable while the console is powered on), configure a `udev` rule and delayed handler service:

```bash
sudo tee /usr/local/bin/hdmi-hotplug.sh > /dev/null << 'EOF'
#!/bin/bash
UP=$(cut -d. -f1 /proc/uptime)
[ "$UP" -lt 20 ] && exit 0
sleep 4
exec /usr/local/bin/hdmi-check.sh
EOF
sudo chmod +x /usr/local/bin/hdmi-hotplug.sh

sudo tee /etc/systemd/system/hdmi-hotplug.service > /dev/null << 'EOF'
[Unit]
Description=Handle HDMI hotplug auto display switch

[Service]
Type=oneshot
ExecStart=/usr/local/bin/hdmi-hotplug.sh
EOF

sudo tee /etc/udev/rules.d/99-hdmi-hotplug.rules > /dev/null << 'EOF'
SUBSYSTEM=="drm", ACTION=="change", RUN+="/usr/bin/systemctl start --no-block hdmi-hotplug.service"
EOF

sudo systemctl daemon-reload
sudo udevadm control --reload-rules
```

- **TV Mode:** When booting with a Micro-HDMI cable connected (or plugging it in while running), `video=DSI-1:d` disables the Waveshare panel at the hardware level so the image scales cleanly as a single display on the TV.
- **Handheld Mode:** When booting without a Micro-HDMI cable (or unplugging it while running), the parameter is automatically removed and the console boots full-screen onto the Waveshare 4.3" DSI display.

---

## 13. MAX98357A I2S Amplifier Setup, PipeWire-ALSA & RetroArch Audio Configuration

For handheld audio output, a **MAX98357A I2S Mono Amplifier** is wired to the Raspberry Pi 4 and configured for unified volume control across the desktop, EmulationStation, and all RetroArch cores.

### 13.1. Physical Pin & GPIO Wiring

| MAX98357A Pin | Raspberry Pi 4 Physical Pin | GPIO Number | Description |
| :--- | :--- | :--- | :--- |
| **VIN** | Pin 2 or Pin 4 | `5V` | Power supply |
| **GND** | Pin 6 (or Pin 9 / 14) | `GND` | Ground |
| **BCLK** | Pin 12 | `GPIO 18` | I2S Bit Clock |
| **LRC** | Pin 35 | `GPIO 19` | I2S Left/Right Clock |
| **DIN** | Pin 40 | `GPIO 21` | I2S Data In |
| **GAIN / SD** | Leave unconnected | — | Default 9dB gain & active mode |

> **Hardware Notes:**
> - The Waveshare 4.3" DSI display does not use GPIO 18, 19, or 21, so there are no pin conflicts.
> - On some clone boards, leaving `SD` floating may keep the amplifier in shutdown mode; if no audio is heard, tie `SD` to **Pin 1 (`3.3V`)**.
> - To reduce hardware gain from the default `9dB` down to `6dB`, connect the `GAIN` pin to `5V` (`VIN`).

### 13.2. Kernel & I2S Overlay Configuration (`/boot/firmware/config.txt`)

On Raspberry Pi OS (Debian Trixie), hardware overlays are managed in `/boot/firmware/config.txt`. Disable the onboard analog audio and enable the I2S DAC overlay:

```bash
sudo nano /boot/firmware/config.txt
```

1. Comment out `dtparam=audio=on`:
   ```ini
   #dtparam=audio=on
   ```
2. Ensure `dtoverlay=vc4-kms-v3d` does **not** include `,noaudio` so HDMI audio remains available.
3. Add the following lines at the end of the file:
   ```ini
   dtparam=i2s=on
   dtoverlay=hifiberry-dac
   ```

Reboot (`sudo reboot`) and verify that the amplifier is recognized and outputs audio:

```bash
# Expected output: card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0
aplay -l

speaker-test -D plughw:0,0 -c 2 -t wav
```

### 13.3. Installing `pipewire-alsa` (EmulationStation SYSTEM VOLUME Control)

Because the MAX98357A lacks a hardware ALSA mixer and Debian Trixie Desktop uses PipeWire without `pipewire-alsa` pre-installed, `amixer -D default` returns empty and EmulationStation's **Sound Settings > SYSTEM VOLUME** slider stays locked at `0%`.

Install `pipewire-alsa` to bridge PipeWire with the ALSA mixer interface:

```bash
sudo apt update && sudo apt install -y pipewire-alsa
```

Verify that the software `Master` mixer control is now exposed on the `default` ALSA device:

```bash
# Expected output: Simple mixer control 'Master',0
amixer -D default
```

EmulationStation's **Start > Sound Settings > SYSTEM VOLUME** (`AudioCard: default`, `AudioDevice: Master`) is now fully functional and directly controls the system's PipeWire volume level.

### 13.4. Setting the RetroArch Audio Driver to `sdl2`

Checking the compiled RetroArch binary features shows `PulseAudio: no` and `SDL2: yes`:

```bash
/opt/retropie/emulators/retroarch/bin/retroarch --features | grep -i -E "alsa|pulse|sdl2|pipewire"
```

To prevent games from bypassing the PipeWire/ALSA mixer at 100% volume and ensure consistent volume scaling with EmulationStation's **SYSTEM VOLUME**, set the audio driver to `sdl2` across all configurations:

```bash
sed -i '/^audio_driver/d; /^audio_device/d' /opt/retropie/configs/*/retroarch.cfg
printf '\naudio_driver = "sdl2"\n' >> /opt/retropie/configs/all/retroarch.cfg
```

After restarting EmulationStation, volume adjustments made via the desktop panel (`wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.15`), EmulationStation's **SYSTEM VOLUME** slider, and inside SNES/GBA/GBC games stay completely synchronized.

### 13.5. Automatic Audio Output Switching Between TV (HDMI) and MAX98357A

When both the MAX98357A I2S DAC and HDMI audio sinks are active simultaneously, a user-level PipeWire watcher service ensures the default audio sink switches automatically—routing audio to the TV/monitor whenever Micro-HDMI is connected and falling back to the MAX98357A speaker when unplugged.
