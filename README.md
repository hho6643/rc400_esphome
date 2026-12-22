# RC400_esphome
RC400 Intellifire Fireplace remote control replacement through Home Assistant / ESPHome.  This is for the situation where ...

1. You want to use Home Assistant to control your fireplace
2. You have a fireplace or insert with IntelliFire (e.g., Heat & Glo, Quadra-Fire, Majestic, etc.)
3. You don't have a Intellifire WiFi unit 
4. You do have a RC400 remote (RF, 915 MHz nominal)

# Why
* The RC400 remote control is slow & clunky.
* I didn't want to pay $250 for the Intellifire WiFi controller
* It seemed like a fun home automation projected.

# What it sends
* Fireplace on / off
* Flame level adjustment
* Fan speed adjustment
* Timer on / off & timer setting
* Cold climate control on / off
* Thermostat on / off  & temperature set point
* Room temperature broadcast from something that isn't the RC400 - I'm using a SwitchBot BLE thermometer

# What it receives
* Current fireplace on / off status
* Current Cold Climate Pilot light status
* Current fan speed from fireplace 
* Fan on/off status (still might be a little buggy)
* "3 min fan delay for warmup" message from fireplace
* Current flame height from fireplace
* RC400 broadcast room temperature
* Thermostat setpoint
* Thermostat on / on status
* Timer status
* Remaining time on timer
* "HOT" status from fireplace

# What hardware & software you need 
* An IntelliFire fireplace or Insert.  I have a Heat & Glo I35 Natural Gas Insert.
* XIAO ESP32S3 & Wio-SX1262 Kit with 3D case from Seeed Studio (SKU 113110064), or equivalent -> send & receive transmissions with the fireplace 
* ESPHome Device Builder -> configuring & flashing the ESP32 with the send & receive control software
* Home Assistant

# What else I used to build this, but you don't need to use it
* Nooelec RTL-SDR v5 Bundle - NESDR Smart HF/VHF/UHF (100kHz-1.75GHz) Software Defined Radio -> sniffing transmissions between the RC400 & fireplace
* SDRangel -> traffic sniffing & capturing
* ChatGPT -> Figuring out the messages from the remote, most of the coding

## 📚 Documentation

| Guide | Description |
|---|---|
| [🚀 Getting Started](docs/getting_started.md) | Complete step-by-step installation guide, including instructions for users new to ESPHome |
| [🔍 Seek Mode](docs/seek_mode.md) | Discover your fireplace's RF frequency, fireplace address, and remote address |
| [📡 RC400 Protocol](docs/rc400_protocol.md) | Technical documentation of the reverse-engineered RC400 wireless protocol |
| [⚙️ File Layout](docs/file_layout.md) | How the project files are laid out  |

**New to ESPHome?** Start with the [Getting Started Guide](docs/getting-started.md).



