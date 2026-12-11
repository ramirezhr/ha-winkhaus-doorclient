# Winkhaus Doorclient for Home Assistant

[![GitHub Release](https://img.shields.io/github/release/ramirezhr/ha-winkhaus-doorclient?style=for-the-badge)](https://github.com/ramirezhr/ha-winkhaus-doorclient/releases)
[![License](https://img.shields.io/github/license/ramirezhr/ha-winkhaus-doorclient?style=for-the-badge)](https://github.com/ramirezhr/ha-winkhaus-doorclient/blob/main/LICENSE)
[![HACS](https://img.shields.io/badge/HACS-Default-orange?style=for-the-badge)](https://github.com/hacs/integration)
[![Quality Scale](https://img.shields.io/badge/quality_scale-platinum-e5e4e2?style=for-the-badge)](https://github.com/ramirezhr/ha-winkhaus-doorclient/blob/main/custom_components/winkhaus_doorclient/quality_scale.yaml)
[![Maintainer](https://img.shields.io/badge/maintainer-ramirezhr-blue?style=for-the-badge)](https://github.com/ramirezhr)

Custom integration to control and monitor **Winkhaus Door Systems** (blueMotion+ and EAV4+) via local API.

This integration communicates directly with your door controller over the local network. **No cloud connection required.**

![Logo](https://raw.githubusercontent.com/home-assistant/brands/master/custom_integrations/winkhaus_doorclient/logo.png)

---

## ✨ Features

### 🚀 Version 2.0+ (Push Mode)

* **⚡ WebSocket Real-time Updates:** Instant status changes with <0.5s latency
* **🔄 Push Communication:** WebSocket primary, HTTPS fallback for maximum reliability
* **📊 Almost No HTTPS At All:** While the WebSocket is up, push mode makes ~288 requests a day over that socket and practically none over HTTPS - against ~1,440 HTTPS requests a day in pure polling mode
* **🛡️ Triple Safety Net:** Protocol pings (20s) + Watchdog (300s) + scheduled fetch (600s)
* **📈 Connection Statistics:** Uptime, reconnect count and link status as lock attributes

### 🔓 Core Features

* **🔓 Lock Control:** Lock (Night Mode), Unlock (Day Mode), and Open (Pull Latch)
* **🚪 Door Status:** Binary sensor showing if door is physically open or closed
* **🌗 Day/Night Mode:** Dedicated select entity to switch between modes
* **⚠️ Error State Sensor:** Reports hardware faults (motor blocked, overcurrent, low battery)
* **🔁 Clear Errors Button:** Resets a fault state on the lock without a power cycle
* **🔍 Auto-Discovery:** Automatically finds devices via Zeroconf/mDNS
* **🔐 Secure Local Connection:** HTTPS with legacy SSL compatibility
* **🛡️ Network Resilience:** Rides out a short outage on the last known state, then reports unavailable rather than guessing
* **🔄 Smart Reauth:** Automatic password update prompts via Repairs dashboard
* **🏠 Multi-Lock Support:** Unlimited locks, each with independent WebSocket connection

---

## 🚪 Supported Devices

Tested against **blueMotion+** (`BM+71003`, firmware 1.6.2) over its local
HTTPS and WebSocket API.

**EAV4+** is recognised by its serial number prefix and shown accordingly.
The protocol is the same, but the model has not been tested by the author -
reports either way are welcome.

Battery-powered models are not covered. The lock reports a `battery` field
that stays at `0` on mains-powered hardware, and the fault vocabulary
includes `batterylow`, so such a device may work - but nothing here has been
verified against one.

Requirements:

* The lock must be reachable on the local network (port 443 for HTTPS,
  port 80 for the WebSocket)
* One config entry per lock; several locks are supported side by side

---

## 💡 What You Can Do With It

**Lock the door on a schedule or when leaving.** The lock, unlock and open
actions map to the door's night mode, day mode and latch, so ordinary
`lock.lock` automations work as expected.

**React to the door opening.** The door contact is a separate binary sensor,
independent of the lock state, and updates within a second in push mode.

**Notice a fault before it becomes a problem.** The error sensor reports a
blocked motor or overcurrent, and the Clear Errors button resets the state
without a power cycle.

**Watch the connection.** The lock entity carries uptime and reconnect
counters as attributes, which makes a flaky WiFi link visible instead of
mysterious.

---

## ⚠️ Known Limitations

**On an EAV4+, door position needs the magnet clip.** There the door contact
is optional: the lock reports `open` or `closed` only when a clip is fitted
**and** declared in the doorControl app, under Parameter as **Magnetklipp
vorhanden**. Otherwise the answer is `nocontact`, and the door sensor stays
`unknown` rather than claiming the door is shut. That is an installation
setting, not a model limitation - switch the parameter on, or fit the clip,
and the sensor starts reporting on its own. A blueMotion+ has no such option
and always reports the position. Lock state and day/night mode are
unaffected on both.

**The connection drops occasionally.** The lock's WebSocket implementation
does not follow the specification closely; a strict parser rejects the odd
frame and closes the connection. Reconnect and HTTPS fallback handle it, and
sessions of more than 48 hours are normal, but the log will show the odd
`WS session ended` entry.

**A rejected command cannot be traced to its cause.** The lock does not echo
request identifiers, so a rejection is attributed to the most recent request
by timing. That is accurate while a single command is in flight, which is
the normal case.

**Counters reset when Home Assistant restarts.** `connection_count` and the
uptime attributes describe the current Home Assistant session, not the
lifetime of the lock. The lock's own operation counters do persist.

**No battery reporting.** See Supported Devices above.

**Entities keep their last state for about nine minutes, then go
unavailable.** A short outage should not make the dashboard flicker, so the
last known state stays up while a reconnect runs - measured on a live lock,
that takes well under a minute even when the first attempt fails. Once
nothing has arrived for nine minutes, the entities become unavailable
instead: the bolt can be thrown with a key,
the keypad or the app while nothing is listening, so a state nobody has
confirmed for that long is a claim about the past. A repair issue appears
after three failed updates, and the first message from the lock brings the
entities straight back.

If you have automations that test for a state directly, such as
`is_state('lock.front_door', 'locked')`, note that the condition is false
while the entity is unavailable. Guard those with `has_value()` if an
outage should not count as "not locked".

---

## 🔑 Prerequisites

**Enable external API access on the lock.** Out of the box the lock answers
every API call with `api unavailable` and HTTP 200, no matter which account
or password is used - so a correct password looks like a wrong one. In the
doorControl app:

1. Open the door on the start screen and tap the **gear icon**
2. **System** > **Parameter**
3. Switch on **Externe API aktivieren** ("Enable external API")
4. Tap **Übernehmen** to save

This needs an account with the **Administrator** role. The lock also has to be
on the same network as Home Assistant.

---

## 🚀 Installation

### Option 1: Marketplace (Home Assistant 2026.11 and newer)

1. Go to **Settings** > **Marketplace**
2. Search for **"Winkhaus Doorclient"**
3. Click the integration, then **Download**
4. Restart Home Assistant if you are asked to

The Marketplace is built into Home Assistant from 2026.11 on; HACS does not need to be
installed separately, and an existing HACS installation is migrated on first start.

### Option 2: HACS (Home Assistant 2026.10 and older)

1. Open **HACS** in Home Assistant
2. Go to **Integrations**
3. Click **+ Explore & Download Repositories**
4. Search for **"Winkhaus Doorclient"**
5. Click on the integration
6. Click **Download**
7. Restart Home Assistant

> **Note:** If the integration is not listed, you may need to add it as a custom repository:
> 1. HACS → Integrations → Top right menu (⋮) → **Custom repositories**
> 2. Add URL: `https://github.com/ramirezhr/ha-winkhaus-doorclient`
> 3. Category: **Integration**

### Option 3: Manual Installation

1. Download `custom_components/winkhaus_doorclient` from the [latest release](https://github.com/ramirezhr/ha-winkhaus-doorclient/releases)
2. Copy the folder to `config/custom_components/` directory
3. Restart Home Assistant

---

## ⚙️ Configuration

### Auto-Discovery (Recommended)

1. Ensure Winkhaus door is on the same network as Home Assistant
2. Go to **Settings** → **Devices & Services**
3. Discovered device should appear automatically
4. Click **Configure**
5. Enter password (default username: `admin`)

### Manual Setup

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for **Winkhaus Doorclient**
4. Choose setup method:
   * **Search via Network:** Auto-scan for devices
   * **Manual Input:** Enter Serial Number and IP Address

### Removing the Integration

**Settings → Devices & Services → Winkhaus Door → ⋮ → Delete**

That removes the config entry, its device and all entities, and closes the
connection to the lock. Nothing is written to the door itself, so it keeps
running with whatever mode it was last set to - a lock left in day mode stays
in day mode.

If you installed through HACS and want the files gone as well, uninstall the
integration in HACS afterwards and restart Home Assistant.

> Automations and dashboard cards referring to the removed entities are not
> cleaned up automatically. Home Assistant will show them as unavailable
> until you edit or delete them.

### Changing Connection Settings

If the lock's IP address, user name or password changes, there is no need to
remove and re-add the integration - which would lose entity IDs, history and
every automation referring to them.

**Settings → Devices & Services → Winkhaus Door → ⋮ → Reconfigure**

Leave the password field empty to keep the current one. The serial number
cannot be changed, since a different lock needs its own entry.

> Discovered devices usually update their IP on their own via Zeroconf. That
> only works within a subnet, so a lock in a separate IoT VLAN needs this step.

---

## 🔧 Connection Modes

The integration supports two operation modes:

### 1️⃣ Push Mode (Default - Recommended)

**Best for:** Real-time control and instant status updates

*Called "Hybrid" up to 2.7.0. The name changed because the behaviour did: it really was a hybrid while the WebSocket carried the pushes and HTTPS did the polling. Since 3.0.0 everything travels over the socket and HTTPS is only the fallback - which is what Home Assistant calls `local_push`. The stored option value is unchanged, so nothing needs reconfiguring.*

* ⚡ WebSocket primary: Commands in <0.5s
* 🛡️ Scheduled backstop: Fetches every 600s, over the socket as well, and only when nothing else is coming through
* 📡 Protocol pings: Keeps connection alive every 20s
* 🔄 Auto-recovery: Reconnects automatically

**Performance:**
- Requests/Day: ~288, over the WebSocket; HTTPS only when the socket is unavailable
- Command Latency: <0.5s
- Status Latency: <1s - the lock pushes changes as they happen

**Which transport carries what, in push mode:**

| Traffic | Transport |
|---|---|
| Status pushes from the lock | WebSocket |
| Scheduled fetch every 600s | WebSocket, HTTPS if the socket cannot carry it |
| Watchdog nudge after 300s of silence | WebSocket |
| Status request right after the handshake | WebSocket |
| Commands (lock, unlock, open, day/night) | WebSocket, HTTPS if the socket cannot carry it |
| Reads (system state, configuration) | WebSocket, HTTPS if the socket cannot carry it |
| Watchdog's recovery fetch | HTTPS, deliberately |
| Refresh right after a command that went over HTTPS | HTTPS, deliberately |

The last two are the only callers that ask for HTTPS on purpose: the first
because it runs precisely when the socket has stopped answering, the second
because a command that had to fall back has no socket to read the result
from either.

### 2️⃣ Classic Polling Mode

**Best for:** Maximum compatibility

* 🔌 HTTPS-only: No WebSocket
* ⚙️ Configurable: 30-300s interval (default: 60s)
* 📶 Simple: Works on any network

**Performance:**
- HTTPS Requests/Day: ~1,440 (at 60s, all of them over HTTPS by design)
- Command Latency: 2-3s
- Status Latency: 0-60s - a change is only noticed at the next poll

**To switch modes:**
Settings → Devices & Services → Winkhaus Door → Configure → Select mode

---

## 🧩 Entities Created

Entity IDs are derived from the serial number, so they are identical on every
installation. The examples below use the serial `SERIAL123`.

| Entity ID | Type | Description |
|-----------|------|-------------|
| `lock.winkhaus_door_serial123_lock` | Lock | Main control (Lock/Unlock/Open) |
| `binary_sensor.winkhaus_door_serial123_door` | Binary Sensor | Door contact (Open/Closed) |
| `select.winkhaus_door_serial123_mode` | Select | Day/Night mode selector |
| `button.winkhaus_door_serial123_clear_errors` | Button | Clears a fault state on the lock |
| `sensor.winkhaus_door_serial123_lock_cnt` | Sensor | Total lock operations |
| `sensor.winkhaus_door_serial123_unlock_cnt` | Sensor | Total unlock operations |
| `sensor.winkhaus_door_serial123_error_cnt` | Sensor | Error counter |
| `sensor.winkhaus_door_serial123_error_state` | Sensor | Current fault as an enum, with `all_errors` and `error_count` attributes (diagnostic) |
| `sensor.winkhaus_door_serial123_connection_mode` | Sensor | Push or Polling (diagnostic) |

**Display names** follow the name configured on the lock itself. A door named
"Front Door" shows up as *Front Door Lock*, *Front Door Mode* and so on, while
the entity IDs stay tied to the serial number.

### Lock Attributes

The lock entity carries the current status plus connection statistics:

| Attribute | Description |
|-----------|-------------|
| `state` | `open` or `closed` |
| `locked` | `true` or `false` |
| `mode` | `day` or `night` |
| `last_update_from_device` | Timestamp of the last status the lock reported |
| `websocket_connected` | Whether the WebSocket link is currently up |
| `connection_count` | WebSocket connections since Home Assistant started |
| `current_uptime` | Length of the current session as `HH:MM:SS` |
| `current_uptime_seconds` | The same value as a number, for templates and graphs |

Hours keep counting past 24, so a two-day session reads `48:30:23` rather than
switching format.

### Fault States

The error sensor is a declared enum, so its values show up as choices in the
automation editor rather than having to be typed:

| State | Meaning |
|-------|---------|
| `none` | No fault |
| `blocked` | Motor blocked |
| `overcurrent` | Overcurrent |
| `batterylow` | Low battery |
| `unknown_fault` | A code this integration does not know yet |

If a firmware reports something outside that list it becomes `unknown_fault`
and is written to the log; the raw value stays visible in the `all_errors`
attribute. If you ever see it, the log line has everything needed for an
issue.

---

## 🎮 Services

### Custom Services

* `winkhaus_doorclient.set_day_mode` - Switch to day mode (unlocked/trap)
* `winkhaus_doorclient.set_night_mode` - Switch to night mode (locked)
* `winkhaus_doorclient.get_system_state` - Write the full system state to the Home Assistant log (for troubleshooting)

---

## 📝 Example Automations

### Auto-lock at Night

```yaml
automation:
  - alias: "Lock door at bedtime"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: winkhaus_doorclient.set_night_mode
        target:
          entity_id: lock.winkhaus_door_serial123_lock
```

### Door Opened Notification

```yaml
automation:
  - alias: "Door opened notification"
    trigger:
      - platform: state
        entity_id: binary_sensor.winkhaus_door_serial123_door
        to: "on"
    action:
      - service: notify.mobile_app
        data:
          message: "Front door has been opened!"
```

### Morning Auto-unlock (Workdays Only)

```yaml
automation:
  - alias: "Unlock door in the morning"
    trigger:
      - platform: time
        at: "07:00:00"
    condition:
      - condition: state
        entity_id: binary_sensor.workday_sensor
        state: "on"
    action:
      - service: winkhaus_doorclient.set_day_mode
        target:
          entity_id: lock.winkhaus_door_serial123_lock
```

### Fault Notification

```yaml
automation:
  - alias: "Winkhaus Fault Alert"
    trigger:
      - platform: state
        entity_id: sensor.winkhaus_door_serial123_error_state
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.state != 'none' }}"
    action:
      - service: notify.mobile_app
        data:
          title: "🔐 Door Fault"
          message: "Winkhaus door reports: {{ trigger.to_state.state }}"
```

### WebSocket Disconnected for a While

```yaml
automation:
  - alias: "Winkhaus Connection Alert"
    trigger:
      - platform: state
        entity_id: lock.winkhaus_door_serial123_lock
        attribute: websocket_connected
        to: false
        for:
          minutes: 10
    action:
      - service: notify.mobile_app
        data:
          title: "🔐 Door Connection Issue"
          message: "WebSocket down for 10 minutes. HTTPS fallback is still active."
```

---

## 🏠 Multi-Lock Support

The integration fully supports multiple Winkhaus locks:

### How it Works

Each lock operates independently with:
* ✅ Dedicated WebSocket connection
* ✅ Independent coordinators
* ✅ Its own credentials and derived key material
* ✅ Individual offline handling

The HTTPS side shares Home Assistant's pooled client session, which is the
documented approach and keeps connection handling in one place - it is the one
thing the locks do not each have their own of.

### Setup Multiple Locks

Simply add each lock as a separate integration:

1. **Settings** → **Devices & Services**
2. **+ Add Integration** → **Winkhaus Doorclient**
3. Configure each lock with its unique serial number

### Example: Lock All Doors

```yaml
automation:
  - alias: "Lock All Doors at Night"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: lock.lock
        target:
          entity_id:
            - lock.winkhaus_door_serial123_lock  # Front door
            - lock.winkhaus_door_serial456_lock  # Back door
            - lock.winkhaus_door_serial789_lock  # Garage
```

---

## 🔒 Security

### Encryption & Authentication

* **HTTP path:** HTTPS with TLS 1.2 on port 443
* **WebSocket path:** plain `ws://` on port 80 - the transport itself is not
  encrypted; every frame inside it is encrypted with AES-256-CCM at the
  application layer
* **Key Exchange:** X25519 Elliptic Curve Diffie-Hellman
* **Authentication:** PBKDF2 with HMAC-SHA1 challenge-response
* **Local Only:** No cloud servers, all communication stays on your network

### Important Notes

* ✅ Everything the integration sends and receives is **encrypted**: by TLS on
  the HTTPS path, by AES-256-CCM on the WebSocket
* ⚠️ On the WebSocket that encryption is the **only** layer. The lock refuses
  a WebSocket upgrade on its TLS port, so there is no `wss://` to switch to -
  this is a device limitation, not a setting. Someone capturing traffic on the
  same network sees frame headers, counters, lengths and timing, which is
  enough to tell that a lock is there and roughly when it is being operated.
  The contents stay closed as long as the password and the serial number do.
* ✅ Communication **only within local network**
* ✅ **No data** sent to external servers
* ⚠️ Uses self-signed certificates on the HTTPS path (device limitation)

### Best Practices

1. 🔐 Change default admin password
2. 🌐 Use a separate IoT VLAN for locks - this is the practical answer to the unencrypted WebSocket transport above
3. 🚫 Restrict network access to HA server only
4. 🔄 Keep integration updated

### Why Legacy SSL?

The integration uses `SECLEVEL=1` to maintain compatibility with the door controller's embedded firmware (common requirement for IoT devices).

---

## 🔧 Troubleshooting

### Connection Failed

**Symptoms:** Integration won't connect, shows errors during setup

**Solutions:**
- Verify device is reachable: `ping <door_ip>`
- Check port 443 (HTTPS) and port 80 (WebSocket) are open
- Verify username (default: `admin`) and password
- Try rebooting the door controller (power cycle)

### Entities Show "Unavailable"

**Symptoms:** All entities gray/unavailable

**Solutions:**
- Check Home Assistant logs for errors
- The integration raises a repair alert after three failed polls, and keeps showing the last known state until nothing has arrived for nine minutes - after that the entities go unavailable
- Connection auto-recovers when the device comes back online
- If persistent, try reloading the integration

### WebSocket Not Connecting

**Symptoms:** Logs show "WS Connection failed" or "WS Auth Failed"

**Solutions:**
1. **Switch to Polling Mode** (temporary workaround)
   - Settings → Devices → Winkhaus Door → Configure → Classic Polling
2. **Check Firewall:** Ensure port 80 is not blocked
3. **Verify Firmware:** Update door controller if available
4. **Enable Debug Logging:**
   ```yaml
   logger:
     logs:
       custom_components.winkhaus_doorclient: debug
       websockets.client: debug
   ```

### Frequent Reconnects

**Symptoms:** The `connection_count` attribute climbs steadily, `current_uptime` rarely
reaches more than a few hours

**Solutions:**
- Improve WiFi signal strength to the door controller
- Reduce network congestion and check for interference
- Look for `WS session ended after HH:MM:SS` in the log to see how long sessions last
- Occasional reconnects are normal and handled automatically; commands keep working
  through the HTTPS fallback while the link is down

### Commands Not Working

**Symptoms:** Lock/unlock commands don't execute

**Solutions:**
- Verify lock is powered (24V supply)
- Check device logs for error messages
- Test manual command via Developer Tools
- Switch to Polling mode to bypass WebSocket

---

## 📋 Diagnostics

When reporting a problem, attach a diagnostics export - it saves a round of
questions:

**Settings → Devices & Services → Winkhaus Door → ⋮ → Download Diagnostics**

The file contains the connection state, session and reconnect counters, both
coordinator intervals, the protocol counters and the lock's firmware and
counters. Serial number, IP addresses, user name and password are removed
automatically, so the file is safe to attach to a public issue.

---

## 🐛 Debug Logging

Enable detailed logging:

```yaml
logger:
  default: info
  logs:
    custom_components.winkhaus_doorclient: debug
    custom_components.winkhaus_doorclient.api: debug
    websockets.client: debug
```

Then check: **Settings** → **System** → **Logs**

Look for:
- `WS Auth OK` - WebSocket connected successfully
- `WS Status Update` - Status pushes received
- `Command sent via WS to` - Commands sent via WebSocket
- `WS session ended after` - How long a session lasted before reconnecting
- `Lock rejected` - The lock refused a request, including which one
- `% sending keepalive ping` - Protocol pings active

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

### Running the Tests

```bash
pip install -r requirements_test.txt
pytest tests/ -q          # 321 tests, about three minutes
mypy custom_components/   # strict mode, clean
```

The suite covers the protocol as well as the integration: the listener
tests build genuine AES-CCM frames and the handshake tests perform a real
X25519 exchange against a simulated lock, so a change to the IV
construction or the counter handling fails there rather than on the wire.

Some tests exist purely to hold a promise. `test_entity_identity.py` pins
every unique ID, because changing one orphans the registry entry of every
existing installation without any error appearing. If it turns red, that is
the point.

---

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---

## 📚 Additional Resources

- **Roadmap:** [What's planned and what isn't](ROADMAP.md)
- **Documentation:** [GitHub Wiki](https://github.com/ramirezhr/ha-winkhaus-doorclient/wiki)
- **Issues:** [GitHub Issues](https://github.com/ramirezhr/ha-winkhaus-doorclient/issues)
- **Discussions:** [GitHub Discussions](https://github.com/ramirezhr/ha-winkhaus-doorclient/discussions)
- **Community:** [Home Assistant Forum thread](https://community.home-assistant.io/t/winkhaus-bluemotion-eav4-motor-locks-in-home-assistant/1035497) - questions, setup help and feedback

---

## 🙏 Credits

- **Integration Author:** [@ramirezhr](https://github.com/ramirezhr)
- **Protocol:** Worked out by observing the device's local API, plus a good deal of trial and error
- **Hardware:** [Winkhaus blueMotion+ / EAV4+](https://www.winkhaus.de/)

---

*Disclaimer: This is a custom integration and not an official product of Winkhaus.*

**Made with ❤️ for the Home Assistant Community**
