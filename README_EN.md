# n2n Room-based Virtual LAN (Minecraft Co-op over the Internet)

> **中文版见 [README.md](README.md)** · English: this file

## Zero: three steps (most players only need this)

1. **Download and install** `n2n-lan-setup-1.2.4.exe`. You get a desktop shortcut with the app icon, and the installer ships its own uninstaller.
2. **The host clicks "Create room".** The client installs the virtual adapter, allows the firewall rule and picks a server on its own. A few seconds later the status turns to Connected and you get an **8-character invite code** (e.g. `4Z9G-VLDK`, copyable and with a QR code).
3. **The friend pastes the code and clicks "Join".** Both sides show Connected.

> The client checks GitHub for a newer release on startup (once per 24 hours, silently in the background). When one exists, a banner appears at the top with a Download button and a "don't remind me for this version" option. The version button in the header (`版本 v1.2.4`) runs a manual check.

Then, in Minecraft: the host clicks "Open to LAN" → the world shows up directly in your
friend's Multiplayer list. If the list is stale, use Direct Connect with `10.x.0.1:25565`.

No public server, no port forwarding, no need to know what community / keys / subnets mean.
Sections 1–10 below are the deep technical details (self-hosting a supernode, Linux/macOS
joining, IPv6, troubleshooting) — normal play does not need them.

---

Turn two (or more) PCs on different networks into the
**same "room"**, so the game thinks you are on one local area network.
Built for **Minecraft (Java) and any game with a LAN/co-op mode**.

```
Public server (supernode, UDP 7654)
        │  Only does "room registration + NAT hole punching";
        │  peers connect P2P once established
        │  (falls back to server relay when hole punching fails)
   ┌────┴────┐
 Host PC      Friend PC
(10.x.0.1)   (10.x.0.2)
  └────┬─────┘
   Same room = same community (virtual LAN: ping each other,
   see each other's Minecraft LAN worlds)
```

- Engine: **n2n v3.1.1** (GPL open source, lucktu static build for Windows x64)
- Client app: **Room Manager** under `client/` (Python + tkinter, stdlib only)
- Virtual NIC driver: **OpenVPN TAP-Windows Adapter V9** (official signed components)

---

## 1. Deploy the Server (a machine with a public IP)

### Linux (recommended)
```bash
# Upload server/deploy_supernode.sh to the server and run (default UDP 7654):
bash deploy_supernode.sh          # custom port: bash deploy_supernode.sh 9527
```
The script: installs build deps → compiles n2n 3.1.1 → registers a systemd service
(auto-start on boot) → opens the firewall port.

**Also open the UDP port** in your cloud vendor's security group / firewall console.

### Windows server
Put `server/supernode.exe` and `server/start_supernode.bat` in the same folder and
run the bat as Administrator (it opens the firewall automatically).
Optional: `start_supernode.bat 7654 MyFederationName` silences the default-federation
WARNING in the supernode log (supernode-side only; clients need no change).

### Docker (backup)
```bash
bash deploy_supernode_docker.sh   # community image qida/n2n
```

**Verify the server**: `systemctl status n2n-supernode`, `ss -ulnp | grep 7654`.

---

## 2. Client Usage (install on every participating PC)

> **No-Python build (recommended)**: `n2n-lan-client.zip` ships a prebuilt
> `n2n_room_manager.exe` (PyInstaller single file, includes the Python runtime and GUI),
> so **friends do NOT need to install Python**. Unzip and double-click `start.bat`
> (or `n2n_room_manager.exe`). If Python 3 is already installed, you can also run
> `n2n_room_manager.py` (source version).

1. **Unzip** `n2n-lan-client.zip` anywhere (keep `bin/`, `driver/`, `tools/` next to the exe).
2. Double-click `start.bat` (or `n2n_room_manager.exe`) to open the Room Manager.
3. At the top, enter the server address: `your-server-public-ip:7654`, click **Save**.
4. Click **Install/Check TAP Driver** (required once; click "Yes" on the UAC prompt).
5. Click **Allow edge in Firewall** (click "Yes" on the UAC prompt).
6. **Host**: click "Create Room (I'm host)" → a room code is generated automatically.
   - Tick **Password**: a 6-digit room password is generated too — **send it separately**
     to friends (it is mixed into the encryption key derivation; wrong password cannot join);
   - Untick **Password**: a **no-password room** — the room code is the only credential.
7. **Friend**: paste the room code → (enter the password for password rooms) → click
   "Join Room" (virtual IP is auto-suggested; you can edit it, it must match the room's subnet).
8. Both status bars show "Connected"; they should `ping 10.x.0.1` each other.

> **Language**: the UI is bilingual (中文 / English). On a non-Chinese Windows it opens
> in English automatically; you can switch it anytime in "Tools & Settings → Language".

### Room code format

**8-character room code**, e.g. `J7N3-WD8Y`:

- Drawn from a 32-character alphabet — `23456789ABCDEFGHJKLMNPQRSTUVWXYZ` (no `0/1/I/O`,
  which are easy to mistype or mishear) — for 32^8 ≈ 1.1 trillion combinations;
- The code deterministically derives every parameter via `sha256("n2n-lan|" + code)`:
  community `room-j7n3-wd8y`, virtual subnet `10.x.0` (x comes from hash bytes 2–4, range 2–251),
  and the transport key (first 16 hex chars of the hash);
- The same code yields the same room on any machine, with no central server needed. Case and
  the `-` separator are normalised automatically.

**Invite code** = room code (+ optional server address):

```
J7N3-WD8Y@203.0.113.10:7654
```

The part after `@` is the server; without it the built-in public nodes are used. "Copy invite code"
in the host's window produces exactly this string — the friend pastes the whole thing.

**Room password (optional)**: ticking "Password" generates a separate **6-digit** password to
send privately. The final key = `sha256(room-code key:password)` first 16 hex chars, so
**wrong password → different key → cannot decrypt peer traffic → cannot join**, even if the
room code leaks. No-password rooms use the derived key directly.

**Legacy long code** `community@subnet#key` (e.g. `mc-pixel-creeper-1234@10.88.0#Ab3CdEfGhJ`)
still works — paste it into the Join box or pass it as the script's first argument.

### Linux client (when a friend uses Linux)

**Way A (easiest, no n2n needed)**: the Linux Minecraft Java edition connects straight
to the host's public IP: Multiplayer → Add Server → `your-public-ip:25565`
(requires TCP 25565 forwarded on the host router).

**Way B (join the n2n room, same experience as the Windows client)**:
use `client/join_room_linux.sh`:
1. Install n2n **v3** edge (**must be v3**, protocol-compatible with the server;
   distro apt packages are mostly old 2.x and are NOT compatible).
   Recommended: lucktu prebuilt Linux x64 build:
   ```bash
   wget https://github.com/lucktu/n2n/raw/master/Linux/n2n_v3_linux_x64_v3.1.1_r1255_static_by_heiye.tar.gz
   tar -xzf n2n_v3_linux_x64_v3.1.1_r1255_static_by_heiye.tar.gz
   sudo cp edge /usr/local/bin/ && edge --version   # check version
   ```
   (For ARM machines pick `n2n_v3_linux_arm64(aarch64)_v3.1.1_r1255_static_by_heiye.tar.gz`.)
2. Download and run the script (just paste the invite code the client shows, same as a Windows friend):
   ```bash
   wget https://raw.githubusercontent.com/zgs7157/n2n-lan/main/client/join_room_linux.sh
   sudo bash join_room_linux.sh 'J7N3-WD8Y@203.0.113.10:7654'
   # or pass the server separately:
   sudo bash join_room_linux.sh J7N3-WD8Y 203.0.113.10:7654
   ```
   (If raw.githubusercontent is unreachable, prefix the URL with `https://ghproxy.net/`.)
   Linux uses the **same derivation rules** as Windows: the 8-character room code is hashed with
   sha256 into the community, virtual subnet and key, so the same code always lands in the same room.
   The candidate virtual IP is spread by machine-id, the script asks the host for a slot on join, and
   if the host fell back to IPv6 it starts the local forwarder (`udp6_client_forward.py`) automatically.
   The legacy long code `community@10.x.0#key` is still accepted as the first argument.
3. Minecraft Multiplayer → Direct Connect → `10.x.0.1:25565`.

> The script creates a virtual NIC `n2n0` and needs root; clean up as printed on exit.

### macOS client (when a friend uses a Mac)

**Way A (easiest, zero-install, recommended)**: the Mac Minecraft Java edition connects
straight to the host's public IP: Multiplayer → Direct Connect / Add Server →
`your-public-ip:25565` (requires TCP 25565 forwarded on the host router).
No n2n, no driver, no software needed on the Mac — same principle as mobile friends.

**Way B (join the n2n room, same experience as the Windows client)**:
use `client/install_mac.sh` + `client/start_mac.sh`:
1. **Build the n2n edge** (one-click script; works on both Intel and Apple Silicon):
   ```bash
   cd client
   bash install_mac.sh      # Homebrew → build deps → compile n2n 3.1.1 → copy edge to bin/
   ```
   Alternatively `sudo port install n2n` (MacPorts).
2. **Install the TUN/TAP driver** (n2n needs a virtual NIC):
   - **Intel Mac**: `brew install --cask tuntap`, then allow the kernel extension in
     System Settings → Privacy & Security, reboot.
   - **Apple Silicon (M-series)**: the official tuntap kernel extension is restricted
     (needs lowered security policy) — a known n2n pain point on M-series.
     If you can't install it, just use **Way A** (direct connect) — gameplay unaffected.
3. **Launch the client**:
   ```bash
   bash start_mac.sh        # environment self-check, then the GUI (same as Windows)
   ```
4. Minecraft Multiplayer → Direct Connect → `10.x.0.1:25565`.

> Note: the Mac client runs from source (Python + tkinter) and needs Python 3
> (`brew install python-tk`). To package it as a .app, see the comments at the
> end of `client/make_mac_pkg.sh`.

### Room chat (desktop, built into the Windows client)

After creating/joining a room click **Room Chat** — **no extra server needed**:

- Display name: set it at the top of the chat window; saved locally (config.json), loaded next time;
- Send: type at the bottom and press Enter (or click Send); everyone in the room who has the chat window open will receive it;
- How it works: messages are sent as **UDP broadcast** on the virtual LAN (`10.x.0.255:23333`) with a community check in the payload, so messages from other rooms are ignored;
- Stability: most reliable over direct P2P; broadcast can occasionally be dropped when relayed through the server — in-game play is unaffected.

---

## 3. Minecraft Notes

| Topic | Notes |
|---|---|
| Version | **Java and Bedrock editions cannot play together**; everyone must use the same version |
| Way 1 (recommended) | Host: open a world → ESC → "Open to LAN"; friends: Multiplayer → Direct Connect → `10.x.0.1:port` |
| Way 2 | LAN worlds appear in each other's Multiplayer list (multicast; `-E` is enabled by default) |
| Broadcast helper | If LAN discovery is flaky, tick "Auto-start broadcast helper" (WinIPBroadcast) |
| Other games | Any game with LAN/co-op mode works the same (Age of Empires, Red Alert, L4D, emulators, etc.) |

---

## 4. Security & Notes

- **Encryption**: the key derived from the room code is the n2n PSK (AES). Don't share it with
  strangers; to keep other rooms out, just generate a new room code.
- **Ports**: UDP only. Clients need no inbound ports (P2P hole punching); the server must
  open UDP 7654.
- **Antivirus**: the TAP driver and edge are from open-source/official channels; some
  AVs may flag driver installs — normal. Driver files were extracted from the Bugxia
  EasyN2N package (its own exe is an E-language program that may false-positive;
  **this tool does NOT include that exe** — only the official signed driver components).
- **Limit**: one PC can join one room at a time; rooms have no hard cap (≤8 recommended).

---

## 5. Remote Play (friends NOT on the same LAN)

If the server is behind a home LAN (e.g. 192.168.1.4), remote friends **cannot reach
the private IP** — you need one of:

### Option 1: Router port forwarding (preferred; needs public IPv4)
1. Open the router admin page (gateway, usually `192.168.1.1`), log in
   (credentials on the router/ONU label).
2. Find "Port Forwarding / Virtual Server / Port Mapping", add a rule:
   - Protocol: **UDP**; External port: **7654**; Internal IP: **192.168.1.4**; Internal port: **7654**
3. After it takes effect, every client (including you) sets the supernode to
   **your public IPv4:7654** (check it at `https://myip.ipip.net`, e.g. `1.2.3.4:7654`).
4. Home public IPs may change on re-dial; for long-term use set up DDNS on the router.
- The Windows firewall rule is added automatically by `start_supernode.bat` (UDP 7654 in).

### Option 2: Public supernode (backup when no public IP / router locked down)
Use a community-maintained public n2n supernode (e.g. Bugxia/EasyN2N nodes bj/cd/sh/gz).
**Everyone fills in the same public node address**:
- Room isolation is still guaranteed by the room code (community, virtual subnet and transport
  key are all derived from that single string); the key is the transport passphrase;
- Cost: traffic does not pass through your own server; relies on the node's uptime/latency.

### Option 3: Mobile friends join directly (no install; recommended for phones)
n2n cannot run rootless on Android/iOS, so phone friends should connect straight to your MC server:
1. In the desktop tool click **Copy Join Link** and send the link to your friend (it already carries your public IP and room name, e.g. `https://zgs7157.github.io/n2n-lan/join.html?ip=YOUR_PUBLIC_IP&port=25565&room=...`).
2. Your friend opens the link on their phone, sees the server address and taps **Copy Server Address**.
3. Open FCL → Multiplayer → Add Server / Direct Connect → paste the address → Join Server.
- Prerequisite: the router must also forward **TCP 25565 → 192.168.1.4** (a different port from n2n's UDP 7654 — forward both);
- The friend's phone needs no extra software and no root; FCL is the launcher itself.

---

## 6. Troubleshooting

| Symptom | Cause & fix |
|---|---|
| edge log: `supernode ... not responding` | UDP port not reachable: check cloud security group + system firewall + `ss -ulnp` |
| Both "Connected" but no ping | Subnet/key mismatch; or MTU issue — try MTU 1200 in settings |
| High latency | Hole punching failed → relay via server (strict NAT); move server closer; `-S` disables P2P |
| MC can't see each other's world | Version mismatch; or skip multicast and use Direct Connect with the virtual IP |
| Driver install fails | Run `client/driver/tap-windows/9.24.7.exe` manually |
| IP conflict after switching rooms | Set a free virtual IP in the subnet (e.g. .3 / .4) |

---

## 7. Website Visit Stats Dashboard (optional)

The website (served by GitHub Pages) reports visits to a tiny stats service running on **your own server** — no third party involved. A password-protected admin page shows today's / total page views and unique visitors.

### 1. Deploy the stats service (on your server)

Put `server/visit_stats.exe` and `server/start_stats.bat` in the same folder and double-click `start_stats.bat` (Windows; on Linux run `python3 visit_stats.py`). First run creates `stats_config.json` — edit `admin_key` (admin password) and `port` (default 8088), then restart the service.

### 2. Firewall & port forwarding

- Allow inbound TCP 8088 in Windows Firewall.
- Forward TCP 8088 on your router to the server's LAN IP (e.g. 192.168.1.4).

### 3. Admin page (either way works)

- **IPv4**: `http://YOUR_PUBLIC_IP:8088/admin?key=YOUR_ADMIN_KEY` (requires router port forwarding for TCP 8088)
- **IPv6 (recommended, no forwarding needed)**: `http://[YOUR_PUBLIC_IPV6]:8088/admin?key=YOUR_ADMIN_KEY`
  — works directly when your broadband has IPv6 (every device has a public IPv6 address; no router setup). The IPv6 address can change with your ISP, so update the website tracking URLs accordingly.

Shows: today PV/UV, total PV/UV, last 7 days, latest 30 visits (time / IP / page / UA).

### 4. Website tracking

The tracking script lives at the bottom of `docs/index.html` and is **disabled by default** (a commented template is included). To enable it, point `/hit` at your own stats service — **never** put the admin URL with the key (`admin?key=...`) in the public site; the `/hit` endpoint needs no key. Wrap IPv6 addresses in square brackets `[]`, then push (Pages redeploys automatically).

### 5. Stop / remove

End the `visit_stats.exe` process in Task Manager; to remove completely, delete `visits.db` (data) and `stats_config.json` (config).

---

## 8. Phone as Supernode (mobile relay, optional)

When you have no static public IP and cannot change router port forwarding, run the supernode on an **Android phone + Termux** and reach it directly over your mobile data's **public IPv6** — no router setup at all. The server side is a pure UDP relay; **no root is needed** (root is only needed for the PC client's virtual NIC, which is unrelated to the server).

### 1. Phone prep

1. Install **Termux** (F-Droid build recommended).
2. Transfer `server/deploy_supernode_android.sh` to the phone (e.g. into the Download folder), then in Termux run `termux-setup-storage` and:
   ```
   cp /sdcard/Download/deploy_supernode_android.sh ~/
   ```

### 2. One-click deploy

```
bash ~/deploy_supernode_android.sh
```

The script installs dependencies, downloads the lucktu arm64 static build, starts supernode in the background (UDP 7654), and prints your public IPv6.

### 3. How friends connect

Send the printed address (like `[2409:xxxx]:7654`) to your friends and let them put it in the client's "Server" field (IPv4 and IPv6 both supported; separate multiple addresses with commas).

### 4. Notes

- **All participants' networks need IPv6** (almost all Chinese broadband and mobile data have it now).
- After the phone reconnects (airplane mode / reboot / network switch) the IPv6 changes; re-check with `curl -6 https://6.ipw.cn`.
- Keep it plugged in for 24/7 running; install the **Termux:Boot** add-on for autostart (see the script's tail).
- This phone supernode and the home PC supernode are alternatives; the client can hold both addresses for redundancy.

---

## Directory Structure

```
n2n-lan/
├── README.md / README_EN.md
├── LICENSE                   # MIT + NO CLAUDE (MITNC-1.0) for this repo's own code
├── .gitignore
├── server/                      # public server side
│   ├── deploy_supernode.sh      #   Linux one-click (compile + systemd + firewall)
│   ├── deploy_supernode_docker.sh
│   ├── start_supernode.bat      #   Windows server launcher
│   ├── supernode.exe
│   ├── supernode.service        #   systemd template
│   ├── deploy_supernode_android.sh  #   one-click deploy on Android/Termux (no root, IPv6)
│   ├── visit_stats.py           #   website visit stats source (optional; or use visit_stats.exe)
│   └── start_stats.bat          #   Windows stats launcher (optional)
└── client/                      # client (Windows: copy the whole folder for distribution; macOS/Linux: run from source)
    ├── start.bat                #   Windows double-click launcher
    ├── start_mac.sh             #   macOS launcher (self-check + install guidance)
    ├── install_mac.sh           #   macOS one-click setup (build edge + deps + driver guidance)
    ├── make_mac_pkg.sh          #   macOS client folder packager (optional)
    ├── n2n_room_manager.py      #   Room Manager (cross-platform: Windows/macOS/Linux, bilingual UI)
    ├── udp6_client_forward.py   #   IPv4→IPv6 UDP forwarder source (Windows calls the exe; other platforms call this)
    ├── join_room_linux.sh       #   Linux one-click room join
    ├── bin/edge.exe             #   Windows: n2n v3.1.1 edge (lucktu build)
    ├── bin/edge                 #   macOS/Linux: edge (built by install_mac.sh)
    ├── driver/tap-windows/      #   Windows: TAP driver (tapinstall + official installer)
    └── tools/WinIPBroadcast.exe #   Windows: LAN discovery broadcast helper (optional, not in repo)
```

## Open Source & Building

- **Source license**: this repo's own code (Room Manager, deploy scripts) is **MIT + NO CLAUDE (MITNC-1.0)** (see LICENSE).
- **Bundled binaries**: `bin/edge.exe`, `bin/supernode.exe` are from n2n (**GPLv3**,
  github.com/ntop/n2n, lucktu prebuilt); `driver/tap-windows/` are OpenVPN TAP driver
  components (**GPLv2**). Redistribution must respect the respective licenses.
- **WinIPBroadcast.exe is NOT shipped in this repo**: it was extracted from the Bugxia
  EasyN2N package (bugxia.com) with unclear licensing; grab it yourself and place it in
  `client/tools/` if you want the broadcast helper (the app enables it only when the file exists).
- **Build the no-Python exe** (optional):
  ```bash
  python -m PyInstaller --noconsole --onefile --name n2n_room_manager client/n2n_room_manager.py
  ```
  Put the generated exe next to `bin/`, `driver/`, `tools/` and zip the whole folder.
- **Security note**: `client/config.json` contains your room keys/passwords — it is
  .gitignored, never commit it.

## Credits

- n2n engine / Windows binaries: github.com/ntop/n2n, github.com/lucktu/n2n
- TAP driver & broadcast tool: Bugxia EasyN2N (bugxia.com); driver = official signed OpenVPN components
- ghproxy.net mirror used where GitHub was unreachable
