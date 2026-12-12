# Headless Music Player: Music Server + Player Board + Amp

Play a music collection (e.g. FLAC) through an amplifier without a laptop, controlled from an Android phone. Works with any two small Linux boards (Raspberry Pi, Banana Pi, Orange Pi, etc.) running a Debian-based OS (Debian, Raspberry Pi OS, Armbian, Ubuntu).

```
Phone (MALP app) ──controls──▶ Player board + MPD ──audio out──▶ Amp
                                    │
                          reads files over NFS (read-only)
                                    │
                    Server board (music folder, e.g. also used by Jellyfin)
```

| Device | Role |
|---|---|
| **Server** | Stores the music, shares it via NFS. Can run other services (e.g. Jellyfin in Docker). |
| **Player** | Plays the music with MPD. Connected to the amp via 3.5 mm jack, USB DAC or DAC HAT. |
| **Android phone** | Remote control with the MALP app (Gateship-One, open source). |

Tested with: Raspberry Pi 4 (Debian 13) as server, LeMaker Banana Pro (Armbian) as player.
All software used is open source (MPD, mpc, ALSA, NFS, MALP).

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

Tip: give both boards a fixed IP in the router 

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
Repeat this after adding new music if it does not show up.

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

Pick the analog / 3.5 mm / USB DAC output (not anything with `hdmi`). The full line is your **device name**, the part after `CARD=` is your **card name** (`CARD`). To print only the card names:

```bash
aplay -L | grep '^plughw:' | sed 's/^plughw:CARD=\([^,]*\).*/\1/'
```

Notes:

- **Raspberry Pi 5** has no 3.5 mm jack – use a USB DAC or DAC HAT.
- Use `plughw`, not `hw`: `plughw` converts any format to what the chip supports; `hw` fails on many FLAC files.
- Using the card **name** instead of a number keeps working when card numbers change after a reboot or when USB devices are added.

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

### 2.3 Mount the music share from the server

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

### 2.4 Install and configure MPD

```bash
sudo apt install mpd mpc
sudo nano /etc/mpd.conf
```

**Edit the existing lines** (don't add duplicates):

```
music_directory    "/mnt/music"
bind_to_address    "any"
```

Add the output block (use your device name from 2.1):

```
audio_output {
    type        "alsa"
    name        "Amp"
    device      "plughw:CARD=CARD,DEV=0"
    mixer_type  "software"
}
```

No `password` line → no password needed in the app.

### 2.5 Start MPD at boot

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

### 2.6 Scan the library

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

## Daily use

- Play: open MALP, pick music.
- New music added on the server:
  - on the server: `sudo chmod -R a+rX /path/to/music`
  - in MALP: ⋮ → Update database (or `mpc update` on the player)
- Switching off: either leave the player running (a few watts) or shut it down cleanly (power button if the board has one, or `sudo poweroff`), wait for the LEDs to stop, then unplug. Don't just pull the plug — risk of SD card corruption.

### Useful commands (player)

```bash
mpc status          # what's playing
mpc play / pause / next / prev
mpc clear           # empty the queue
mpc update          # scan new/changed files
mpc rescan          # re-read all files and tags
mpc stats           # library size
sudo journalctl -u mpd -n 40 --no-pager   # MPD log
```

---

## Board-specific notes

### Raspberry Pi 3 / 4 (onboard 3.5 mm jack)

- Card name: `Headphones`
- If no `Headphones` card appears: add `dtparam=audio=on` to `/boot/firmware/config.txt` and reboot.
- The onboard jack has some background hiss; a cheap USB DAC sounds noticeably better.

### Raspberry Pi 5

- No 3.5 mm jack. Use a USB DAC or DAC HAT.

### Banana Pro / Banana Pi M1 (Allwinner A20, `sun4icodec`)

The onboard codec is muted by default. Working settings:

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

The 3.5 mm jack is shared with composite video. With low-impedance headphones you hear some crosstalk (both channels on both sides) because of the shared ground; the software routing is correct. Through an amp (high input impedance) this is negligible. Otherwise use a USB DAC.

### Other boards

Run `amixer -c CARD` to list all controls. Look for switches that are `[off]` on the playback path (names containing DAC, Headphone, Line Out, Power Amplifier, Mixer) and turn them on one by one while `speaker-test` is running.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| No sound | Output muted / wrong device | 2.1 and 2.2; board-specific switches |
| `speaker-test` silent / device busy | MPD holds the device | `sudo systemctl stop mpd` before testing |
| Both channels on both sides (headphones) | Shared ground on onboard jack (e.g. A20 boards) | Fine with an amp; otherwise USB DAC |
| Hum from the amp | Ground loop | Plug board and amp into the same power strip; or USB DAC / ground-loop isolator |
| `mpc stats` shows 0 songs | `mpd` user can't read the folders (`Permission denied` in the log) | On the server: `sudo chmod -R a+rX /path/to/music`, then `mpc rescan` |
| `mpc find ... -f` error | Option order | Options go first: `mpc -f "%file%" find album "Name"` |
| App can't connect after reboot | `mpd.service` disabled, or IP changed | 2.5; fixed IP in router |
| Tapping a song doesn't play | MALP default click action | Settings → track click action → Play |
| Every album appears twice in MALP | Tracks of one album have different `DATE` tags (e.g. `1986` and `1986-01-01`). MALP lists album+date combinations but opens albums by name only, so both entries show all songs. Jellyfin edits don't fix this (they stay in Jellyfin's database, not in the files). | Optional, see below. |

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

If the amp is next to the server, skip NFS and run MPD on the server itself:

- Skip Part 1.1 and 2.3.
- In `/etc/mpd.conf` set `music_directory` to the local music path (`/path/to/music`).
- Do Parts 2.1, 2.2, 2.4–2.6 and 3 on the server; in MALP use `SERVER_IP`.
