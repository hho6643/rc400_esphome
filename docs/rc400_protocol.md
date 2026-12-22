# RC400 RF Protocol — Reverse Engineering Notes (from ChatGPT)

This section documents what we have learned about the IntelliFire RC400 wireless communication protocol through RF captures, packet analysis, and testing with an ESP32-S3 and SX1262 radio.

**This is an unofficial, reverse-engineered protocol description.** Some fields have been verified experimentally, while others remain hypotheses. The information may change as additional captures are analyzed.

## 1. RF Characteristics

| Parameter | Observed value |
|---|---|
| Frequency |  913.2 MHz and 916.2 MHz were observed on different fireplaces |
| Modulation | 2-FSK |
| Bitrate | 25,000 bps |
| Frequency deviation | 50 kHz |
| Receiver bandwidth | 234.3 kHz |
| Sync word | `2D D4` |
| Payload length | 25 bytes |
| Payload terminator | `2A` |
| Packet checksum | 8-bit calculated checksum |
| Hardware CRC | Disabled |
| Whitening | Disabled |

These are the settings currently used successfully by this ESPHome implementation. They should not be interpreted as a complete specification for every RC400 device.

The sync word is handled by the radio and is **not included in the 25-byte payload** described below.

## 2. General Packet Structure

All packet byte offsets in this document are zero-based. The first payload byte is byte `0`.

The three packet categories currently being investigated are:

1. **Remote Command Broadcast** — A command transmitted by the physical RC400 remote to the fireplace.
2. **Remote Passive Temperature Broadcast** — A periodic room-temperature report transmitted by the remote.
3. **Fireplace Response** — A status broadcast transmitted by the fireplace, including after some remote commands.

The packets appear to share a common structure.

| Byte(s) | Description | Confidence |
|---|---|---|
| `0` | Packet header/type indicator; `03` in constructed commands | Observed |
| `1–4` | Source device address | High |
| `5–8` | Destination device address | High |
| `9` | Message/command identifier | High |
| `10` | Message subtype or format identifier | Partial |
| `11–22` | Message-specific data | Partial |
| `23` | Packet checksum | High |
| `24` | Packet terminator, `2A` | High |

### Device addressing

Two tested remote/fireplace pairs use:

| Device | Address - Fireplace 1| Address - Fireplace 2 |
|---|---|---|
| RC400 remote | `00 00 A1 AF` | `00 00 39 1B` |
| Fireplace | `15 57 FE BD` | `15 0F B0 9D` |
| Broadcast destination | `FF FF FF FF` | `FF FF FF FF` |

These addresses are specific to the system used for development and should not be assumed to work with another installation.

### Evidence of pairing-specific addressing

We performed a controlled experiment by changing the remote source address from:

`00 00 A1 AF`

to:

`00 00 A1 AD`

The fireplace ignored all transmitted commands using the modified address.

After restoring the original address, the fireplace responded normally.

**Conclusion:** The fireplace checks at least some portion of the remote source address when deciding whether to accept commands.

At least two other independant installations successfully used the same implementation with a different RF channel, fireplace address, and remote address. All supported send and receive commands worked without further modification. This supports the conclusion that these three settings are sufficient for automated control, although it does not establish the complete pairing mechanism for every RC400 system.

---

## 3. Remote Command Broadcast

These packets are transmitted when the user operates the RC400 remote, such as changing the flame level, fan speed, thermostat setpoint, or fireplace power.

### General command layout

| Byte | Value / Meaning | Notes |
|---|---|---|
| `0` | `03` | Observed command header |
| `1–4` | Remote address | Source |
| `5–8` | Fireplace address | Destination |
| `9` | Command code | Identifies the requested operation |
| `10` | `05` | Common command-format byte |
| `11` | Command value | Depends on command |
| `12–13` | `00 00` | Reserved/unknown |
| `14` | `0E` | Common fixed field |
| `15` | `06` | Common fixed field |
| `16` | Command-dependent | See table below |
| `17` | Command-dependent | See table below |
| `18` | Minute-related byte | Currently populated using the clock minute |
| `19` | Command-dependent | See table below |
| `20–22` | `00 00 00` | Reserved/unknown in constructed commands |
| `23` | Checksum | Calculated |
| `24` | `2A` | Terminator |

### Known command encodings

The following values are used by the working ESPHome packet builder.

| Function | RF byte 9 | Byte 11 | Byte 16 | Byte 17 | Byte 19 |
|---|---|---|---|---|---|
| Fan speed | `10` | `00–04` | `01` | `05` | `00` |
| Flame level | `0A` | `01–05` | `02` | `12` | `01` |
| Power ON | `0A` | `05` | `02` | `05` | `01` |
| Power OFF | `0A` | `00` | `02` | `05` | `01` |
| Fireplace timer | `22` | `00–B4` | `01` | `05` | `00` |
| Cold climate pilot | `09` | `00–01` | `01` | `06` | `00` |
| Thermostat | `25` | `00` or `06–1A` | `01` | `05` | `00` |

All values in this table are hexadecimal.

**Important:** Power and flame commands share RF command byte `0A`. They are distinguished by other packet fields.

The ESPHome implementation uses internal command ID `0B` for power control, but transmits RF command `0A`.

### Command value interpretation

- **Fan:** `00` = Off; `01–04` = Fan levels 1–4.
- **Flame:** `01–05` = Flame levels 1–5.
- **Power:** `00` = Off; `05` = On.
- **Timer:** `00–B4` = 0–180 minutes.
- **Cold climate pilot:** `00` = Off; `01` = On.
- **Thermostat:** `00` = Disabled; `06–1A` = 6–26°C setpoint.  The remote supports a higher setpoint, we've deliberately capped it at 26°C in this implementation.  If you want to loosen the constraint, have at it.

### Byte 18 — Minute-related field

Byte 18 appears to be related to the current minute.

The ESPHome implementation currently inserts the minute value (`0–59`) obtained from Home Assistant time.

If valid time is unavailable, it substitutes `00`.

The packet checksum is recalculated after inserting this value.

**Still unknown:** Whether byte 18 is strictly a timestamp, part of a replay-prevention mechanism, or serves another purpose.

Successful operation with the current encoding does not establish the complete semantics of this byte.

---

## 4. Remote Passive Temperature Broadcast

The RC400 remote periodically transmits its measured room temperature to the fireplace.

This allows the fireplace to use the remote as its thermostat temperature sensor.

Our implementation also supports transmitting an equivalent temperature report using a Home Assistant temperature sensor.

### Known temperature-report layout

| Byte | Value / Meaning | Notes |
|---|---|---|
| `0` | `03` | Packet header in constructed reports |
| `1–4` | Remote address | Source |
| `5–8` | Fireplace address | Destination |
| `9` | `26` | Temperature report |
| `10` | `0A` | Temperature-report format |
| `11` | Temperature in °C | Integer |
| `12–13` | `00 00` | Unknown/reserved |
| `14` | `0E` | Observed fixed field |
| `15` | `06` | Observed fixed field |
| `16` | `04` | Temperature-report-specific field |
| `17` | `05` | Temperature-report-specific field |
| `18` | Minute-related value | Not fully understood |
| `19` | `03` | Temperature-report-specific field |
| `20–22` | `00 00 00` | Unknown/reserved |
| `23` | Checksum | Calculated |
| `24` | `2A` | Terminator |

This table describes the packet format currently constructed by the ESPHome implementation. The exact meaning of every constant has not been independently established.

### Temperature encoding

Byte `11` contains the temperature as an unsigned integer in degrees Celsius.

Examples:

| Temperature | Byte 11 |
|---|---|
| 18°C | `12` |
| 20°C | `14` |
| 22°C | `16` |
| 25°C | `19` |

The current transmitter accepts temperatures from **4°C to 38°C**, rounded to the nearest integer.  

Temperatures outside that range are rejected rather than silently clamped.

### Passive temperature reporting

The physical RC400 remote sends temperature reports independently of user button presses.

The ESPHome receiver recognizes these packets by their message type and known device addresses.

When the ESPHome device is configured to use a Home Assistant temperature sensor instead of the physical RC400 remote, it transmits substitute temperature reports every four minutes.

The precise reporting interval of the physical remote, and whether it varies with temperature changes or operating conditions, remain subjects for further investigation.

---

## 5. Fireplace Response / Status Broadcast

The fireplace transmits status packets containing information about its operating state.

These broadcasts have been observed during normal operation and following accepted commands.

Unlike remote commands, the fireplace appears to transmit status information to a broadcast destination.

### Addressing

| Field | Value |
|---|---|
| Source address | Fireplace address |
| Destination address | `FF FF FF FF` |
| Message identifier (byte 9) | `9A` |
| Message format (byte 10) | `0E` |

### Known status-broadcast layout

| Byte | Value / Meaning | Notes |
|---|---|---|
| `0` | Header | Not fully characterized |
| `1–4` | Fireplace address | Source |
| `5–8` | `FF FF FF FF` | Broadcast destination |
| `9` | `9A` | Status broadcast |
| `10` | `0E` | Status message format |
| `11` | Thermostat setpoint | `00` indicates thermostat off |
| `12` | Flame level | `00` = Off; `01–05` = Flame level |
| `13` | Cold climate pilot | Nonzero = Enabled |
| `14` | Fan speed setting | `00–04` |
| `15–17` | Unknown | Not yet decoded |
| `18` | Unit hot indicator | Nonzero = Hot |
| `19` | Operating status | Partially decoded |
| `20` | Timer remaining | Minutes |
| `21–22` | Unknown | Not yet decoded |
| `23` | Checksum | Calculated |
| `24` | `2A` | Terminator |

### Operating status

Byte `19` contains an operating-status value.

The ESPHome implementation currently exposes this byte directly as **Operating Status Raw**.

One observed condition is:

| Byte 19 | Additional condition | Interpretation |
|---|---|---|
| `06` | Fan setting greater than zero | Fan waiting to start |

The physical fan state cannot always be inferred directly from the fan-speed setting.

For example, the fireplace may have a nonzero fan setting while the fan is waiting for sufficient heat or while the unit is cooling down.

The ESPHome implementation therefore uses additional state-tracking logic to infer whether the fan is physically running.

Other operating-status values still require further investigation.

### Status updates and command acknowledgment

When the fireplace accepts certain remote commands, it transmits an updated status broadcast.

In testing, successful commands have also been associated with the fireplace emitting an audible beep.

However, the status broadcast should not yet be described as a formally verified acknowledgment packet.

It is possible that command acknowledgment and periodic status reporting are separate behaviors.

Further RF captures are needed to determine whether there is a distinct acknowledgment message or whether the status broadcast itself serves that purpose.

---

## 6. Checksum Calculation

The packet uses an 8-bit checksum stored at byte `23`.

The checksum calculation implemented in this project is:

```cpp
uint32_t sum = 0x2D + 0xD4;

for (size_t i = 0; i < 23; ++i) {
    sum += packet[i];
}

uint8_t checksum = static_cast<uint8_t>(sum - 1);
```

In mathematical terms:

```text
checksum = (0x2D + 0xD4 + sum(payload[0..22]) - 1) & 0xFF
```

The two sync-word bytes are included in the checksum calculation even though they are not part of the 25-byte payload returned by the SX1262 receiver.

Byte `23` contains the calculated checksum, and byte `24` contains the fixed terminator `2A`.

This checksum detects many transmission errors, but it is **not a cryptographic authentication mechanism**.

---

## 7. What Is Confirmed vs. Still Unknown

### Supported by testing and packet analysis

- RC400 communications can be received using 2-FSK at approximately 915 MHz
- The observed packet format uses 25-byte payloads.
- The sync word is `2D D4`.
- The payload terminator is `2A`.
- Source and destination addresses occupy bytes `1–4` and `5–8`.
- Changing the tested remote's final source-address byte causes the fireplace to ignore commands.
- Restoring the correct address restores command operation.
- The known command encodings can control the fireplace.
- Three independent installations work with different RF channels and device addresses using the same implementation.
- Temperature reports use message identifier `26`.
- Fireplace status broadcasts use message identifier `9A` and subtype `0E`.
- The documented checksum algorithm works with the observed packets.

### Not yet established

- Whether all RC400 systems use the same RF frequency and modulation settings.
- Whether remote and fireplace addresses are globally unique.
- How addresses are assigned or exchanged during pairing.
- Whether additional pairing or authentication fields exist.
- The exact function of byte `18`.
- The meaning of every operating-status value.
- The meaning of all currently unidentified packet bytes.
- Whether the fireplace sends a separate acknowledgment packet.
- Whether different firmware versions use additional packet formats.

---

*These findings are based on reverse engineering and practical testing, not manufacturer-provided protocol documentation. Contributions, additional RF captures, and corrections are welcome.*
