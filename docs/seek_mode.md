## 🔍 Seek Mode — Discover Your Fireplace's RF Settings

The fireplace and remote use a unique pairing. Testing on three independent fireplace/remote combinations has shown that configuring the correct RF channel, fireplace address, and remote address is sufficient for all supported send and receive commands to work without further code changes.

The integration includes an experimental **Address Seek** feature with two modes: **Automatic** and **Manual**. Neither requires manually capturing or decoding RF transmissions.

### What Seek Mode discovers

| Setting | Description |
|---|---|
| **RF Frequency** | The radio frequency used by your fireplace |
| **Fireplace Address** | The 4-byte address identifying your fireplace |
| **Remote Address** | The 4-byte address of your paired RC400 remote |

### Before starting

Install the RC400 integration and connect the ESP32/SX1262 hardware to Home Assistant. You can use the initial configuration values; you do not need to know your fireplace's addresses beforehand.

Open the RC400 device page in Home Assistant. Both seek modes are receive-only: the integration does not transmit RC400 commands, and normal fireplace monitoring and control are temporarily suspended. Use the physical remote if you need to operate the fireplace during discovery.

### Automatic Seek (recommended first)

1. Set **Address Seek Mode** to **Automatic**.
2. Press **Address Seek Start**.
3. Wait while the integration scans all 30 RF channels (912.2–918.0 MHz in 0.2 MHz steps). Each channel is monitored for approximately 5 seconds, so a complete sweep takes about 2½ minutes.
4. If a fireplace is detected, the integration selects the channel with the strongest valid fireplace broadcast. If the matching remote has not already been discovered, **RC400 Address Seek Status** displays `Waiting for remote - press a button`.
5. Press a button on your physical RC400 remote during the 60-second listening period. Choose a button appropriate for the current fireplace state.
6. Review the discovered frequency and addresses.

A successful scan ends with `Complete - remote found`. If the remote is not detected, the status is `Complete - remote not discovered`; the fireplace frequency and address may still have been discovered. If no fireplace is detected, try Manual Seek.

### Manual Seek

Manual Seek is useful if Automatic Seek fails, if multiple fireplaces are within radio range, or if you want to investigate a particular channel for longer than five seconds.

1. Set **Address Seek Mode** to **Manual**.
2. Use the manual channel dropdown to select one of the 30 RF channels (for example, channel 6 is 913.2 MHz).
3. Press **Address Seek Start**. The radio listens on the selected channel and the packet counter starts at zero.
4. Watch **RC400 Seek Packets Received** and the discovered addresses. Press an appropriate button on the physical RC400 remote to generate a remote transmission.
5. To investigate another channel, change the channel dropdown while Manual Seek is running. The radio retunes, clears the discovered addresses and packet count, and restarts the five-minute timeout.
6. Press **Address Seek Stop** when finished, or allow the five-minute timeout to expire. Manual Seek continues listening even after both addresses have been discovered.

When Manual Seek times out, the status displays `Complete - manual seek timed out`. The discovered results remain visible. Stopping or completing either seek mode restores the configured operating frequency and normal operation. To switch between Automatic and Manual during a scan, stop the scan first and then start again.

### Review the results

| Home Assistant entity | Information |
|---|---|
| RC400 Address Seek Status | Current progress or completion status |
| RC400 Seek Channel | Selected manual channel or discovered automatic channel |
| RC400 Seek Frequency | Corresponding frequency in MHz |
| RC400 Seek Fireplace Address | Address discovered from a fireplace broadcast |
| RC400 Seek Remote Address | Address discovered from a remote transmission |
| RC400 Seek Remote Destination | Fireplace address targeted by the discovered remote |
| RC400 Seek Packets Received | Number of valid packets received during discovery, including repeated transmissions |

In Manual Seek, fireplace and remote addresses are reported independently. Verify that **RC400 Seek Remote Destination** matches **RC400 Seek Fireplace Address** before using the discovered pair. A nonzero packet count does not necessarily mean both addresses have been discovered. If multiple devices are present, the displayed manual results may change as new packets arrive.

### Configure the discovered settings

Copy the discovered frequency and addresses into the `substitutions:` section of your local ESPHome YAML configuration. Seek Mode does not automatically change these settings.

For example:

```yaml
substitutions:
  rc400_frequency: "913.2MHz"
  rc400_remote_address: "00 00 A1 AF"
  rc400_fireplace_address: "15 57 FE BD"
```

**Important:** These values are examples from one fireplace installation. Replace them with the values discovered for your own equipment.

- `rc400_frequency` uses ESPHome frequency notation, such as `913.2MHz`.
- The addresses must contain exactly four hexadecimal bytes separated by spaces, for example `12 34 AB CD`.

After updating the substitutions, **recompile and upload the ESPHome firmware**. The integration will then use your configured frequency and addresses for normal reception and command transmission.