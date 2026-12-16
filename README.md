# Headless Music Player: Music Server + Player Board + Amp
 
Play a music collection (e.g. FLAC) through an amplifier without a laptop, controlled from an Android phone – plus Bluetooth so any phone app (YouTube Music, Spotify, …) can play through the same amp. Works with any two small Linux boards (Raspberry Pi, Banana Pi, Orange Pi, etc.) running a Debian-based OS (Debian, Raspberry Pi OS, Armbian, Ubuntu).
 
```
Phone (MALP app) ──────controls──────▶ ┐
                                        ├─ Player board ──audio out──▶ Amp
Phone (YouTube Music etc.) ─Bluetooth─▶ ┘   (MPD + BlueALSA)
                                        │
                              reads files over NFS (read-only)
                                        │
                        Server board (music folder, e.g. also used by Jellyfin)
```
 
| Device | Role |
|---|---|
| **Server** | Stores the music, shares it via NFS. Can run other services (e.g. Jellyfin in Docker). |
| **Player** | Plays the music with MPD and receives Bluetooth audio with BlueALSA. Connected to the amp via 3.5 mm jack, USB DAC or DAC HAT. |
| **Android phone** | Remote control with the MALP app (Gateship-One, open source), and Bluetooth audio source. |
 
Tested with: Raspberry Pi 4 (Debian 13) as server, LeMaker Banana Pro (Armbian) + USB Bluetooth dongle as player.
All software used is open source (MPD, mpc, ALSA, BlueZ, BlueALSA, NFS, MALP).
 
The server and the player can also be the **same board** – see [Single-board setup](#single-board-setup).
 
### Placeholders
 
Replace these with your own values:
 
| Placeholder | Meaning | How to find it |
|---|---|---|
| `/path/to/music` | Music folder on the server (host path, **not** the path inside a Docker container) | `ls` / your docker-compose volume |
| `192.168.178.0/24` | Home network range | First three numbers of `hostname -I` + `.0/24` |
| `SERVER_IP` | IP of the server | `hostname -I` on the server |
| `PLAYER_IP` | IP of the player | `hostname -I` on the player |
| `CARD` | ALSA card name of the audio output | Step 2.1 |
| `PHONE_MAC` | Bluetooth address of the phone | Shown in `bluetoothctl` during pairing (Part 4) |
 
Tip: give both boards a fixed IP in the router (FritzBox: Heimnetz → Netzwerk → device → "Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen").
 
---
 
## Part 1 – Server (music storage)
 
### 1.1 Share the music folder via NFS
 
```bash
sudo apt install nfs-kernel-server
sudo nano /etc/exports
```
 
Add (no space between `/24` and `(`):
 
```
/path/to/music  192.168.178.0/24(ro,no_subtree_check)
```
 
- `ro` = read-only, the player cannot change files
- the network range limits access to the home network
 
Apply:
 
```bash
sudo exportfs -ra
```
 
### 1.2 Make the music readable for everyone
 
MPD on the player runs as user `mpd` and needs read access to all folders and files:
 
```bash
sudo chmod -R a+rX /path/to/music
```
 
(`r` = read, `X` = open folders; nothing becomes writable.)
Files copied with `scp` often end up readable only by your user – repeat this after adding new music (see [Adding new music](#adding-new-music)).
 
---
 
## Part 2 – Player (connected to the amp)
 
### 2.1 Find the audio output
 
Connect the amp to the player's 3.5 mm jack, USB DAC or DAC HAT, then:
 
```bash
sudo apt install alsa-utils
aplay -L | grep '^plughw:'
```
 
Example outputs:
 
```
# Raspberry Pi 4
plughw:CARD=Headphones,DEV=0
plughw:CARD=vc4hdmi0,DEV=0
plughw:CARD=vc4hdmi1,DEV=0
 
# Banana Pro (Allwinner A20)
plughw:CARD=sun4ihdmi,DEV=0
plughw:CARD=sun4icodec,DEV=0
 
# USB DAC (typical)
plughw:CARD=Device,DEV=0
```
 
Pick the analog / 3.5 mm / USB DAC output (not anything with `hdmi`). The part after `CARD=` is your **card name** (`CARD`). To print only the card names:
 
```bash
aplay -L | grep '^plughw:' | sed 's/^plughw:CARD=\([^,]*\).*/\1/'
```
 
Notes:
 
- **Raspberry Pi 5** has no 3.5 mm jack – use a USB DAC or DAC HAT.
- Use the card **name**, not the number: numbers can change after a reboot or when USB devices are added.
 
### 2.2 Set the volume / unmute
 
```bash
alsamixer -c CARD
```
 
- ←/→ select a control, ↑/↓ change volume
- **M** toggles mute (`MM` = muted, `00` = on)
- Set the main output to ~80–90 % and control loudness with the amp
 
Some onboard codecs are muted by default and need extra switches – see [Board-specific notes](#board-specific-notes).
 
Test (amp volume low first):
 
```bash
sudo systemctl stop mpd          # if MPD is already installed, it may hold the device
speaker-test -D plughw:CARD=CARD,DEV=0 -c 2 -t wav
```
 
You should hear "Front Left" from the left and "Front Right" from the right speaker.
 
Save mixer settings so they survive reboots:
 
```bash
sudo alsactl store
```
 
### 2.3 Create a shared output `amp`
 
Normally only one program at a time can use the sound output. To let MPD and Bluetooth (Part 4) use it without stopping each other, create a shared output with ALSA's `dmix`:
 
```bash
sudo nano /etc/asound.conf
```
 
```
pcm.ampmix {
    type dmix
    ipc_key 2048
    ipc_perm 0666
    slave {
        pcm "hw:CARD=CARD,DEV=0"
        rate 48000
        format S16_LE
    }
}
 
pcm.amp {
    type plug
    slave.pcm "ampmix"
}
```
 
- `ampmix` mixes several programs into one output
- `ipc_perm 0666` lets programs running as different users (MPD, BlueALSA) share it
- `amp` converts any format (44.1 kHz FLAC, Bluetooth audio) automatically
 
Test:
 
```bash
speaker-test -D amp -c 2 -t wav
```
 
If you only use MPD and never Bluetooth, you can skip this step and use `plughw:CARD=CARD,DEV=0` instead of `amp` below.
 
### 2.4 Mount the music share from the server
 
```bash
sudo apt install nfs-common
sudo mkdir /mnt/music
sudo nano /etc/fstab
```
 
Add:
 
```
SERVER_IP:/path/to/music  /mnt/music  nfs  ro,_netdev,x-systemd.automount  0  0
```
 
```bash
sudo systemctl daemon-reload
sudo mount -a
ls /mnt/music
```
 
### 2.5 Install and configure MPD
 
```bash
sudo apt install mpd mpc
sudo nano /etc/mpd.conf
```
 
**Edit the existing lines** (don't add duplicates):
 
```
music_directory    "/mnt/music"
bind_to_address    "any"
```
 
Add the output block:
 
```
audio_output {
    type        "alsa"
    name        "Amp"
    device      "amp"
    mixer_type  "software"
}
```
 
No `password` line → no password needed in the app.
 
### 2.6 Start MPD at boot
 
```bash
sudo systemctl enable --now mpd
sudo systemctl disable --now mpd.socket
sudo systemctl restart mpd
```
 
Why disable `mpd.socket`: with socket activation, systemd holds port 6600 and MPD ignores `bind_to_address`, so the phone may not be able to connect. With `mpd.service` MPD always runs and uses `/etc/mpd.conf`.
 
Check:
 
```bash
systemctl status mpd        # active (running)
ss -tlnp | grep 6600        # 0.0.0.0:6600 or *:6600 (not 127.0.0.1)
```
 
### 2.7 Scan the library
 
```bash
mpc update --wait
mpc stats                   # Songs should be > 0
```
 
---
 
## Part 3 – Android phone (MALP)
 
1. Install **M.A.L.P.** by Gateship-One (F-Droid or Play Store).
2. Menu → Profiles → **+**
   - Hostname: `PLAYER_IP`
   - Port: `6600`
   - Password: leave empty
3. Profile options:
   - **Use MPD cover: on** (reads `cover.jpg` / embedded art)
   - **Enable streaming from server: off** (would play on the phone, not the amp)
   - **Prefer HTTP cover files: off**
4. Settings → library track click action → **Play** (otherwise a tap only adds to the queue).
 
Phone must be on the same Wi-Fi.
 
---
 
## Part 4 – Bluetooth receiver (YouTube Music, Spotify, any app)
 
The player acts as a Bluetooth speaker. The phone connects to it like headphones; any app's audio comes out of the amp.
 
### 4.1 Check for Bluetooth hardware
 
```bash
sudo apt install bluez
sudo systemctl enable --now bluetooth
bluetoothctl list
```
 
- A `Controller XX:XX:XX:XX:XX:XX <hostname> [default]` line → Bluetooth is available.
- Nothing listed → no Bluetooth hardware. Plug in a USB Bluetooth dongle and check `sudo dmesg | grep -i -E 'bluetooth|hci'` for an `hci0` device.
- `bluetoothctl` hangs → the `bluetooth` service isn't running (Ctrl+C, then `sudo systemctl enable --now bluetooth`).
 
USB dongle tips:
 
- Look for a named Linux-compatible chip: **Realtek RTL8761B/BU** (Bluetooth 5.x, needs firmware – usually included; on Armbian `sudo apt install armbian-firmware`) or **CSR8510** (Bluetooth 4.0, no firmware needed).
- Old Bluetooth 2.0 dongles / "CSR clones" also work but only with PIN pairing (see 4.3) and can be less reliable.
 
### 4.2 Install the Bluetooth audio receiver (BlueALSA)
 
```bash
sudo apt install bluez-alsa-utils
```
 
This installs the BlueALSA daemon and the `bluealsa-aplay` service, which plays received Bluetooth audio to an ALSA device.
 
### 4.3 Pair the phone
 
```bash
sudo bluetoothctl
```
 
Type these **one at a time** (pasting them all at once can lose commands):
 
```
power on
agent on
default-agent
pairable on
discoverable on
```
 
Wait for `Discoverable: yes`. On the phone: Settings → Bluetooth → pair new device → tap the player's hostname.
 
Watch the `bluetoothctl` window and answer prompts:
 
- `Confirm passkey ... (yes/no)` or `Authorize service ... (yes/no)` → `yes`
- `Enter PIN code:` (old Bluetooth 2.0 dongles, "LegacyPairing: yes") → `0000`, and enter `0000` on the phone too
 
When `Paired: yes` / `Pairing successful` appears:
 
```
trust PHONE_MAC
quit
```
 
`trust` lets the phone reconnect automatically later.
 
**If the phone hangs on "Pairing"**, pair from the player side instead. Keep the phone's Bluetooth settings screen open, then in `bluetoothctl`:
 
```
remove PHONE_MAC
scan on
# wait until the phone appears
scan off
pair PHONE_MAC
trust PHONE_MAC
connect PHONE_MAC
```
 
A successful audio connection shows `[NEW] Transport /org/bluez/hci0/dev_.../fd0`.
 
### 4.4 Send Bluetooth audio to the amp
 
`bluealsa-aplay` runs as a service but plays to the system default output, which may be HDMI. Check its start command:
 
```bash
systemctl cat bluealsa-aplay        # note the ExecStart= line, e.g. /usr/bin/bluealsa-aplay -S
sudo systemctl edit bluealsa-aplay
```
 
In the editor, at the top, add (keep the original options, add `-D amp`):
 
```
[Service]
ExecStart=
ExecStart=/usr/bin/bluealsa-aplay -S -D amp
```
 
The empty `ExecStart=` line is required – it clears the original command.
 
```bash
sudo systemctl restart bluealsa-aplay
systemctl status bluealsa-aplay     # should show "-D amp"
```
 
The message `Couldn't open ALSA mixer: Mixer element not found` is harmless: it looked for a "Master" volume control that the card doesn't have.
 
Optional – let the phone's volume buttons control a hardware volume control (find its name with `amixer -c CARD`):
 
```
ExecStart=/usr/bin/bluealsa-aplay -S -D amp --mixer-device=hw:CARD=CARD --mixer-control="CONTROL NAME"
```
 
This control is shared with MPD, so it also changes MALP's loudness.
 
### 4.5 Volume
 
The phone's media volume is applied before the audio reaches the player. Set the phone's media volume to **maximum** while connected and use the amp's knob for loudness. Check:
 
```bash
bluealsa-cli list-pcms
bluealsa-cli volume /org/bluealsa/hci0/dev_XX_XX_XX_XX_XX_XX/a2dpsnk/source
# full volume = L: 127 R: 127
```
 
Streaming services like YouTube Music apply loudness normalisation, so they can still sound a bit quieter than your own FLAC files. Lower MALP's volume slider slightly if you want both to match.
 
---
 
## Daily use
 
- **Own music:** open MALP, pick music.
- **Any app via Bluetooth:** connect the phone to the player's Bluetooth, play in the app.
- Both share the output – pause one before using the other, otherwise you hear them mixed.
- **Switching off:** either leave the player running (a few watts) or shut it down cleanly (power button if the board has one, or `sudo poweroff`), wait for the LEDs to stop, then unplug. Don't just pull the plug — risk of SD card corruption.
 
### Adding new music
 
MPD doesn't notice new files on an NFS share automatically. After copying music to the server:
 
1. On the server: `sudo chmod -R a+rX /path/to/music`
2. In MALP: ⋮ → Update database (or `mpc update` on the player)
 
Jellyfin picks up new files on its own (real-time monitoring or scheduled scan).
 
**From Windows with one command** – save as `upload-music.ps1`:
 
```powershell
param([Parameter(Mandatory)][string]$Source)
 
$server = "user@SERVER_IP"
$player = "user@PLAYER_IP"
$dest   = "/path/to/music"
$name   = Split-Path $Source -Leaf
 
scp -r "$Source" "${server}:$dest/"
ssh $server "chmod -R a+rX '$dest/$name'"
ssh $player "mpc update"
Write-Host "Done: $name"
```
 
Usage: `.\upload-music.ps1 "C:\Music\Album Name"`
(If PowerShell refuses to run scripts: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.)
 
To avoid typing passwords, copy your SSH key to both boards once:
 
```powershell
ssh-keygen
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@SERVER_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@PLAYER_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```
 
Optional automatic hourly MPD update on the player (`crontab -e`):
 
```
0 * * * *  mpc update -q
```
 
### Useful commands (player)
 
```bash
mpc status          # what's playing
mpc play / pause / next / prev
mpc clear           # empty the queue
mpc update          # scan new/changed files
mpc rescan          # re-read all files and tags
mpc stats           # library size
sudo journalctl -u mpd -n 40 --no-pager   # MPD log
systemctl status bluealsa-aplay           # Bluetooth audio player
bluetoothctl devices Paired               # paired phones
```
 
---
 
## Board-specific notes
 
### Raspberry Pi 3 / 4 (onboard 3.5 mm jack)
 
- Card name: `Headphones`
- If no `Headphones` card appears: add `dtparam=audio=on` to `/boot/firmware/config.txt` and reboot.
- The onboard jack has some background hiss; a cheap USB DAC sounds noticeably better.
- Onboard Bluetooth: Pi 3, 4 and 5 have it – no dongle needed.
 
### Raspberry Pi 5
 
- No 3.5 mm jack. Use a USB DAC or DAC HAT.
 
### Banana Pro / Banana Pi M1 (Allwinner A20, `sun4icodec`)
 
- No onboard Bluetooth – use a USB dongle.
- The onboard codec is muted by default. Working settings:
 
```bash
amixer -c sun4icodec sset 'Power Amplifier' 85%
amixer -c sun4icodec sset 'Power Amplifier DAC' on
amixer -c sun4icodec sset 'Power Amplifier Mixer' on
amixer -c sun4icodec sset 'Power Amplifier Mute' on      # "on" = sound ON (confusing name)
amixer -c sun4icodec sset 'Left Mixer Left DAC' on
amixer -c sun4icodec sset 'Right Mixer Right DAC' on
amixer -c sun4icodec sset 'Right Mixer Left DAC' off     # keep off, otherwise left leaks into right
sudo alsactl store
```
 
- The 3.5 mm jack is shared with composite video. With low-impedance headphones you hear some crosstalk (both channels on both sides) because of the shared ground; the software routing is correct. Through an amp (high input impedance) this is negligible. Otherwise use a USB DAC.
 
### Other boards
 
Run `amixer -c CARD` to list all controls. Look for switches that are `[off]` on the playback path (names containing DAC, Headphone, Line Out, Power Amplifier, Mixer) and turn them on one by one while `speaker-test` is running.
 
---
 
## Troubleshooting
 
| Problem | Cause | Fix |
|---|---|---|
| No sound | Output muted / wrong device | 2.1 and 2.2; board-specific switches |
| `speaker-test` silent / device busy | MPD holds the device | `sudo systemctl stop mpd` before testing, or use the shared `amp` device (2.3) |
| Both channels on both sides (headphones) | Shared ground on onboard jack (e.g. A20 boards) | Fine with an amp; otherwise USB DAC |
| Hum from the amp | Ground loop | Plug board and amp into the same power strip; or USB DAC / ground-loop isolator |
| `mpc stats` shows 0 songs | `mpd` user can't read the folders (`Permission denied` in the log) | On the server: `sudo chmod -R a+rX /path/to/music`, then `mpc rescan` |
| `mpc find ... -f` error | Option order | Options go first: `mpc -f "%file%" find album "Name"` |
| MALP can't connect | MPD not running (e.g. stopped for a test, or failed after a config change), or IP changed | `systemctl status mpd`, `sudo journalctl -u mpd -n 30`; `sudo systemctl start mpd`; 2.6; fixed IP in router |
| Tapping a song doesn't play | MALP default click action | Settings → track click action → Play |
| Every album appears twice in MALP | Tracks of one album have different `DATE` tags (e.g. `1986` and `1986-01-01`). MALP lists album+date combinations but opens albums by name only, so both entries show all songs. Jellyfin edits don't fix this (they stay in Jellyfin's database, not in the files). | Optional, see below. |
| `bluetoothctl` hangs | Bluetooth service not running | Ctrl+C, `sudo systemctl enable --now bluetooth` |
| `bluetoothctl list` shows nothing | No Bluetooth hardware | USB Bluetooth dongle (4.1) |
| Phone stuck on "Pairing" | Old dongle / pairing prompt not answered | Answer prompts in `bluetoothctl`; PIN `0000`; or pair from the player side (4.3) |
| `bluealsa-aplay: Couldn't open BlueALSA source PCM: Device or resource busy` | The `bluealsa-aplay` service already holds the stream | Don't run it by hand; configure the service (4.4) |
| Bluetooth plays, but not through the amp | Service plays to the default (HDMI) output | 4.4 (`-D amp`) |
| Bluetooth quieter than MALP | Phone media volume below max; streaming loudness normalisation | 4.5 |
 
### Optional: normalise DATE tags to the year (server)
 
Changes the files' tags (audio untouched). Back up first.
 
```bash
sudo apt install flac
cd /path/to/music
 
# dry run – only lists what would change
find . -name '*.flac' -print0 | while IFS= read -r -d '' f; do
  d=$(metaflac --show-tag=DATE "$f" | head -n1 | cut -d= -f2)
  y=${d:0:4}
  if [ -n "$d" ] && [ "$d" != "$y" ]; then echo "$f: $d -> $y"; fi
done
 
# apply
find . -name '*.flac' -print0 | while IFS= read -r -d '' f; do
  d=$(metaflac --show-tag=DATE "$f" | head -n1 | cut -d= -f2)
  y=${d:0:4}
  if [ -n "$d" ] && [ "$d" != "$y" ]; then sudo metaflac --remove-tag=DATE --set-tag=DATE="$y" "$f"; fi
done
```
 
Then rescan in Jellyfin (Dashboard → Libraries → Scan) and run `mpc update --wait` on the player.
 
---
 
## Single-board setup
 
If the amp is next to the server, skip NFS and run everything on the server itself:
 
- Skip 1.1 and 2.4.
- In `/etc/mpd.conf` set `music_directory` to the local music path (`/path/to/music`).
- Do 2.1–2.3, 2.5–2.7, Part 3 and Part 4 on the server; in MALP use `SERVER_IP`.
 
