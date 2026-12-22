# RC400_esphome
RC400 Intellifire Fireplace remote control replacement through Home Assistant / ESPHome.  This is for the situation where you don't have a Intellifire WiFi unit in your fireplace, you just have a RC400 remote (RF, 915 MHz nominal) and you want to automate your fireplace control.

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

# What's been used
* Heat & Glo I35 Natural Gas Insert 
* Nooelec RTL-SDR v5 Bundle - NESDR Smart HF/VHF/UHF (100kHz-1.75GHz) Software Defined Radio -> sniffing transmissions between the RC400 & fireplace
* SDRangel -> traffic sniffing & capturing
* XIAO ESP32S3 & Wio-SX1262 Kit with 3D case from Seeed Studio (SKU 113110064) -> send & receive transmissions with the fireplace 
* ESPHome Device Builder -> configuring & flashing the ESP32 with the send & receive control software
* ChatGPT -> Figuring out the messages from the remote, most of the coding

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

## File Layout

- `rc400_esphome.yaml`: RC400 radio parameters, packet handler, sensors, controls, state machine, and automations. 
- `rc400_protocol.h`, `rc400_state.h`: header files that handle transmission, state decoding, etc
- `rc400_local_example.yaml`: example **local** main ESPHome configuration. 
- `boards\xiao_esp32_sx1262.yaml`: board-specific configuration for XIAO ESP32S3 & Wio-SX1262 Kit.  If somebody else has a new kit, we can add it in.


## 🚀 Quick Start Guide — For New ESPHome Users

If you are new to ESPHome, the following instructions will walk you through the entire process of getting your RC400-controlled fireplace connected to Home Assistant.

Assuming you use the recommended Seeed Studio hardware, no soldering, custom wiring, or programming experience is required. You also do not need a software-defined radio (SDR), knowledge of RF protocols, or any of the other equipment used to reverse engineer the RC400 protocol.

These instructions assume that you already have a working Home Assistant installation and a functioning RC400 remote paired with your fireplace.

The overall process is:

1. Purchase and assemble the hardware.
2. Install ESPHome Device Builder.
3. Import the provided configuration and configure your credentials.
4. Install the firmware on the ESP32.
5. Add the device to Home Assistant.
6. Discover your fireplace's RF frequency and addresses.
7. Update the configuration and begin controlling your fireplace.

### 1. Purchase the hardware

The recommended hardware is:

- **Seeed Studio XIAO ESP32S3 & Wio-SX1262 Kit with 3D Case (SKU 113110064)**
- A USB-C cable capable of transferring data (not a charge-only cable)
- A USB power supply for powering the device after installation

Make sure you purchase the kit that includes the Wio-SX1262 radio, not just a standalone XIAO ESP32S3 board. The ESP32 provides Wi-Fi connectivity and runs the ESPHome software, while the SX1262 radio communicates with your fireplace and RC400 remote.

The configuration provided in this repository is designed for this specific hardware combination. Other ESP32/SX1262 hardware combinations may work but will require a different board configuration.

### 2. Assemble and connect the hardware

If you purchased the recommended kit:

1. Attach the included antenna to the radio.
2. Connect the XIAO ESP32S3 to your computer using a USB-C data cable.

That's it! The hardware assembly is complete.

There is no need to open your fireplace, modify its wiring, or install anything inside it. The ESP32 communicates wirelessly with the fireplace, just as your existing RC400 remote does.

**Always connect the antenna before powering up the device.**

### 3. Download the ESPHome configuration file

Download the following file from this repository:

- [rc400_local_example.yaml](rc400_local_example.yaml)
- [Direct download (raw YAML file)](https://raw.githubusercontent.com/hho6643/rc400_esphome/main/rc400_local_example.yaml)

If downloading from the GitHub file viewer, use the **Download raw file** button. If your browser displays the raw file instead of downloading it, save the page as a file with a `.yaml` extension.

This is the only file you need to download manually.

The local configuration contains references to the remaining software and hardware configuration files in this GitHub repository. ESPHome will automatically retrieve those files when building the firmware.

You do not need to clone the GitHub repository, download the C++ header files, or install any additional RC400-specific software.

The example configuration is also already set up to use ESPHome's secrets file for your Wi-Fi credentials and API encryption key.

### 4. Install ESPHome Device Builder

ESPHome Device Builder is the application used to configure, compile, install, and update the software running on your ESP32.

There are two recommended ways to run ESPHome Device Builder:

#### Option A: Standalone desktop application

This version runs directly on your computer. It is the version I use.

- [ESPHome Desktop — Downloads and instructions](https://github.com/esphome/esphome-desktop)

Download and install the appropriate version for your computer's operating system.

#### Option B: Home Assistant app/add-on

ESPHome Device Builder can also run within a supported Home Assistant installation and can be accessed from the Home Assistant sidebar.

- [ESPHome Device Builder for Home Assistant](https://github.com/esphome/device-builder)

If you are running Home Assistant OS, look for ESPHome Device Builder in the Home Assistant app/add-on store.

You only need one of these two options. If you already have ESPHome Device Builder installed, you can continue using your existing installation.

#### ESPHome Device Builder vs. the Home Assistant ESPHome integration

These are two different things:

- **ESPHome Device Builder** is used to configure, compile, and install firmware on your ESP32.
- **The ESPHome integration in Home Assistant** allows Home Assistant to communicate with the ESP32 and provides access to the fireplace controls and sensors.

You will use both during this installation process, but ESPHome Device Builder does not need to remain running for your fireplace controls to work once the device is configured.

### 5. Create your ESPHome project

Open ESPHome Device Builder.

Create a new device/project using the **Import from file** option, if available, and select the `rc400_local_example.yaml` file that you downloaded in Step 3.

If your version of ESPHome Device Builder does not offer an import option:

1. Create a new device using the standard setup wizard.
2. Open the newly created device configuration by clicking **Edit**.
3. Replace the entire generated YAML configuration with the contents of `rc400_local_example.yaml`.
4. Save the configuration.

You do not need to install the firmware generated by the standard setup wizard.

For additional help getting started with ESPHome Device Builder, see the official ESPHome documentation:

- [Getting Started with ESPHome](https://esphome.io/install/getting-started/)

The imported configuration is nearly ready to use as-is. Before installing the firmware, you just need to configure your Wi-Fi credentials and API encryption key.

### 6. Configure your Wi-Fi credentials and API encryption key

ESPHome needs three pieces of information before it can build and install the firmware:

- Your Wi-Fi network name (SSID)
- Your Wi-Fi password
- An API encryption key to secure communication between Home Assistant and your ESPHome device

The provided `rc400_local_example.yaml` file is already configured to retrieve these values from ESPHome's `secrets.yaml` file:

```yaml
substitutions:
  wifi_ssid: !secret wifi_ssid
  wifi_password: !secret wifi_password
  api_encryption_key: !secret rc400_receiver__encryption_key
```

You do not need to modify these lines. Instead, you need to make sure that the corresponding entries exist in your ESPHome secrets file.

#### What is the ESPHome secrets file?

ESPHome provides a special configuration file called `secrets.yaml` that allows you to store sensitive information, such as passwords and encryption keys, separately from your device configurations.

The secrets file is shared by the device configurations within your ESPHome Device Builder instance. This means that you can configure your Wi-Fi credentials once and reuse them across multiple ESPHome devices.

The `!secret` notation in a device's YAML configuration tells ESPHome to look up the corresponding value in the secrets file when compiling the firmware.

This also makes it easier to share your device configuration when requesting troubleshooting assistance without exposing your passwords or encryption keys.

#### Configure your secrets file

From the main ESPHome Device Builder dashboard, open the **Secrets** editor, typically located in the upper-right corner of the dashboard.

Add the following entries to your secrets file:

```yaml
wifi_ssid: "YOUR_WIFI_NETWORK_NAME"
wifi_password: "YOUR_WIFI_PASSWORD"
rc400_receiver__encryption_key: "YOUR_API_ENCRYPTION_KEY"
```

Replace the placeholder values with your actual Wi-Fi credentials and a newly generated API encryption key.

Note that there are **two underscores** between `receiver` and `encryption` in the name of the encryption key entry. The name must match the reference in the device configuration exactly.

If you already have other ESPHome devices, your secrets file may already contain the `wifi_ssid` and `wifi_password` entries. If so, you can reuse those entries and simply add the new RC400 encryption key.

Do not delete or overwrite any existing secrets used by your other devices, and do not create duplicate entries with the same name.

The recommended XIAO ESP32S3 hardware uses 2.4 GHz Wi-Fi. Make sure your wireless network supports 2.4 GHz connections.

#### Generate an API encryption key

The API encryption key is used to secure communication between Home Assistant and your ESPHome device. It is not your Wi-Fi password or your Home Assistant password.

You can generate a valid encryption key using the key generator in the official ESPHome documentation:

- [ESPHome Native API — Encryption](https://esphome.io/components/api/#configuration-variables)

ESPHome Device Builder also generates an encryption key when you create a new device using its standard setup wizard. If you created a device using the wizard, you can copy the generated key before replacing its configuration with the RC400 configuration.

Copy the generated key into the `rc400_receiver__encryption_key` entry in your secrets file.

The encryption key must be a valid 32-byte, Base64-encoded key. Do not simply make up a password to use as the encryption key.

Save your secrets file when you are finished. You may need to retrieve the encryption key from this file when adding the device to Home Assistant.

For additional information about ESPHome secrets, see:

- [ESPHome — Using Secrets](https://esphome.io/guides/yaml/#secrets-and-the-secrets-yaml-file)

**Important:** Never publicly share your `secrets.yaml` file. It may contain credentials for multiple devices on your network.

#### Optional: Set the Home Assistant area

Open your RC400 device configuration by clicking **Edit** in ESPHome Device Builder.

Near the top of the configuration file, you will see:

```yaml
esphome:
  area: Kitchen
```

Change `Kitchen` to the room or area where your fireplace is located, if desired. This provides Home Assistant with the suggested area for the device.

For example:

```yaml
esphome:
  area: Living Room
```

#### Leave the fireplace-specific settings unchanged for now

The local configuration also contains several optional settings:

```yaml
  # rc400_frequency: "913.2MHz"
  # rc400_remote_address: "00 00 A1 AF"
  # rc400_fireplace_address: "15 57 FE BD"
  # rc400_external_temperature_entity: sensor.rc400_external_temperature
```

In YAML, a line beginning with `#` is a comment and is ignored by ESPHome.

Leave these lines commented out for the initial installation. You will discover your fireplace's frequency and addresses using Seek Mode after the device has been installed and integrated into Home Assistant.

The external temperature entity is an optional advanced feature that allows you to use a Home Assistant temperature sensor instead of the temperature sensor in the physical RC400 remote. It is not required for normal operation.

#### Leave the packages section unchanged

The `packages:` section at the bottom of the local configuration tells ESPHome where to retrieve the RC400 software and the hardware configuration for the recommended Seeed Studio kit.

ESPHome automatically downloads these files from GitHub when building the firmware. You do not need to download or edit them yourself.

At this point, assuming you are using the recommended hardware, your configuration is ready for its initial installation.

### 7. Install the firmware on the ESP32

Save your configuration and click **Install** in ESPHome Device Builder.

For the initial installation, the ESP32 needs to be connected via USB.

#### If you are using the standalone desktop version

Make sure the ESP32 is connected to your computer using a USB-C data cable.

Select the appropriate USB/serial installation option in ESPHome Device Builder and follow the on-screen instructions. You may be prompted to select the serial port associated with your ESP32.

#### If you are using Device Builder within Home Assistant

You can connect the ESP32 directly to the computer running Home Assistant and select the appropriate installation option.

Alternatively, if the ESP32 is connected to the computer you are using to access Home Assistant, you can use a supported browser-based installation option.

You can also download the compiled firmware from ESPHome Device Builder and install it using:

- [ESPHome Web](https://web.esphome.io/)

Browser-based USB installation generally requires a supported browser such as Google Chrome or Microsoft Edge.

#### Wait for the installation to complete

The initial installation may take several minutes, or considerably longer on slower computers, particularly if this is your first ESPHome device.

ESPHome needs to:

1. Download the necessary development tools and libraries.
2. Retrieve the RC400 project files from GitHub.
3. Compile the firmware.
4. Upload the firmware to the ESP32.

You can watch the progress in the ESPHome Device Builder installation window.

Once installation is complete, the ESP32 should restart and connect to your Wi-Fi network.

#### Troubleshooting the initial installation

If the ESP32 is not detected over USB:

- Make sure you are using a USB cable that supports data transfer. Some USB cables only provide power.
- Try another USB cable or USB port.
- If using a browser-based installer, try Chrome or Edge.
- If necessary, put the XIAO ESP32S3 into bootloader mode by holding the BOOT button while connecting it to USB, then releasing the button.

If ESPHome reports a configuration or compilation error:

- Make sure all three required entries exist in your `secrets.yaml` file.
- Check that the secret names match the references in the device configuration exactly.
- Verify that you are using a valid API encryption key.
- Check that you have not accidentally modified the YAML indentation.
- Make sure the computer running ESPHome Device Builder has internet access so it can retrieve the required files.

If the firmware installs successfully but the device does not connect to Wi-Fi:

- Verify your Wi-Fi network name and password in the secrets file.
- Make sure your network supports 2.4 GHz Wi-Fi.
- Move the ESP32 closer to your wireless access point if necessary.
- Check the ESPHome device logs for connection errors.

#### Future installations can be performed wirelessly

Once the initial installation is complete and the ESP32 is connected to Wi-Fi, subsequent firmware updates can normally be performed wirelessly using **Over-The-Air (OTA)** installation.

You should not need to reconnect the device to your computer for future configuration changes or software updates.

### 8. Add the device to Home Assistant

Once the ESP32 is connected to your Wi-Fi network, Home Assistant should automatically discover it.

In Home Assistant, navigate to:

**Settings → Devices & services**

1. Locate the newly discovered ESPHome device.
2. Click **Add** or **Configure**, depending on your Home Assistant version.
3. Enter the API encryption key if prompted. This is the key you stored in the `rc400_receiver__encryption_key` entry in your ESPHome secrets file.
4. Complete the integration setup.
5. Assign the device to the appropriate area, if prompted.

#### If the device is not automatically discovered

You can add it manually:

1. Navigate to **Settings → Devices & services**.
2. Click **Add integration**.
3. Search for **ESPHome**.
4. Enter the IP address or hostname of your ESP32.
5. Provide the API encryption key if requested.

You can usually find the ESP32's IP address in the ESPHome device logs or in your router's list of connected devices.

If you use separate networks or VLANs for your IoT devices, make sure Home Assistant can communicate with the ESP32. Automatic discovery may not work across separate networks, even when direct communication is possible.

The ESPHome native API uses TCP port 6053 by default.

For additional information, see:

- [Home Assistant — ESPHome Integration](https://www.home-assistant.io/integrations/esphome/)

#### Open the RC400 device page

Once the device has been added, open its device page in Home Assistant through **Settings → Devices & services → ESPHome**.

You should see the RC400 fireplace controls, sensors, and address discovery tools.

Do not be concerned if some sensors show unknown or unavailable values at this point. The device has not yet been configured with your fireplace's specific RF settings.

Do not attempt to operate the fireplace using the Home Assistant controls until you have completed the discovery and configuration steps below.

### 9. Discover your fireplace's RF settings

Your fireplace and its paired RC400 remote communicate using a specific RF frequency and device addresses.

The project includes a built-in, experimental discovery feature called **Seek Mode**, which allows you to discover these settings without any additional hardware or knowledge of RF protocols.

Place the ESP32 within radio range of your fireplace and make sure your original RC400 remote is available and working.

On the RC400 device page in Home Assistant:

1. Set **Address Seek Mode** to **Automatic**.
2. Press **Address Seek Start**.
3. Allow approximately 2½ minutes for the device to scan the available RF channels.
4. Monitor **RC400 Address Seek Status** for progress.
5. If the status displays `Waiting for remote - press a button`, press an appropriate button on your physical RC400 remote. You have approximately 60 seconds to do this.
6. Wait for the discovery process to complete.

A successful automatic scan should end with the status `Complete - remote found`.

Record the following three values:

| Home Assistant entity | Information |
|---|---|
| **RC400 Seek Frequency** | Your fireplace's RF frequency |
| **RC400 Seek Fireplace Address** | Your fireplace's unique address |
| **RC400 Seek Remote Address** | Your paired RC400 remote's address |

Also verify that **RC400 Seek Remote Destination** matches **RC400 Seek Fireplace Address**. This is particularly important if there are multiple RC400-controlled fireplaces within radio range.

Seek Mode is receive-only. It listens to communications between your existing fireplace and remote without transmitting RC400 commands. Normal monitoring and control through ESPHome are temporarily suspended while a scan is running.

You can continue using your physical RC400 remote during discovery.

If Automatic Seek does not successfully discover all three values, refer to the detailed **Seek Mode — Discover Your Fireplace's RF Settings** section below, including the Manual Seek option.

**Important:** Seek Mode discovers the settings but does not automatically save them to your ESPHome configuration. You must complete the next step before the fireplace controls will work.

### 10. Update your ESPHome configuration with the discovered RF settings

Once Seek Mode has successfully identified your fireplace's frequency, fireplace address, and remote address, return to ESPHome Device Builder.

Click **Edit** on your RC400 device to reopen its YAML configuration.

Locate the following three commented-out lines in the `substitutions:` section:

```yaml
  # rc400_frequency: "913.2MHz"
  # rc400_remote_address: "00 00 A1 AF"
  # rc400_fireplace_address: "15 57 FE BD"
```

Remove the `#` and the space immediately following it from each of these three lines, and replace the example values with the values discovered by Seek Mode.

This is known as *uncommenting* a line in YAML.

Your complete local configuration should now look similar to the following:

```yaml
esphome:
  area: Kitchen

substitutions:
  wifi_ssid: !secret wifi_ssid
  wifi_password: !secret wifi_password
  api_encryption_key: !secret rc400_receiver__encryption_key

  rc400_frequency: "913.2MHz"
  rc400_remote_address: "00 00 A1 AF"
  rc400_fireplace_address: "15 57 FE BD"

  # rc400_external_temperature_entity: sensor.rc400_external_temperature

packages:
  rc400:
    url: https://github.com/hho6643/rc400_esphome
    ref: main
    files:
      - rc400_esphome.yaml
      - boards/xiao_esp32_sx1262.yaml
    refresh: 1h
```

**Important:** The frequency and addresses shown above are examples from one fireplace installation. You must replace them with the actual values discovered for your fireplace.

When editing the configuration, keep the following in mind:

- The frequency must include the `MHz` suffix.
- Each address must consist of exactly four hexadecimal bytes separated by spaces.
- Make sure you enter the remote address and fireplace address on their respective lines.
- Retain the quotation marks around the frequency and addresses.
- Make sure the three RF settings are no longer commented out.
- Preserve the indentation shown in the example. YAML uses indentation to determine its structure. Use spaces, not tabs.
- Make sure there is only one `substitutions:` section in your local configuration.
- Leave the three `!secret` references unchanged.
- Leave the external temperature entity commented out unless you specifically want to configure that feature.
- Leave the `packages:` section unchanged.

You do not need to make any changes to your `secrets.yaml` file during this step.

#### Install the updated firmware wirelessly

Save the configuration and click **Install** in ESPHome Device Builder.

Since the ESP32 is already connected to your Wi-Fi network, select the **Wirelessly** installation option. This is also known as an Over-The-Air (OTA) update.

You do not need to connect the ESP32 to your computer with a USB data cable again, although it must remain powered on and connected to your Wi-Fi network.

ESPHome will:

1. Compile the firmware using your updated configuration.
2. Upload the new firmware to the ESP32 over Wi-Fi.
3. Restart the ESP32.

Once the ESP32 restarts, it should automatically reconnect to Home Assistant using its new fireplace-specific RF settings.

You do not need to remove or re-add the device in Home Assistant, change the API encryption key, or repeat the Seek Mode discovery process.

### 11. Test your fireplace controls

Return to the RC400 device page in Home Assistant.

If everything has been configured correctly, you should now be able to monitor and control your fireplace directly from Home Assistant.

I recommend testing the following functions, where supported by your fireplace:

- Fireplace power on and off
- Flame height adjustment
- Fan speed adjustment
- Timer settings
- Cold climate pilot control
- Thermostat on and off
- Thermostat temperature setpoint
- Fireplace status reporting
- Room temperature reporting

Perform your initial tests while physically present at the fireplace so you can verify that commands are being received and that the reported status matches the actual fireplace state.

Keep in mind that some fireplace functions may not respond immediately. For example, the fireplace may delay starting its fan until it has warmed up sufficiently, and the fan may continue running after the flame has been turned off. These are normal fireplace behaviors.

You can continue using your original RC400 remote alongside Home Assistant. The ESPHome device uses the discovered address of your existing paired remote, so a separate fireplace pairing procedure should not be necessary.

By default, the original RC400 remote remains the source of room temperature information. Using a Home Assistant temperature sensor instead is optional and requires additional configuration.

#### If the fireplace does not respond

If the ESPHome device is online in Home Assistant but the fireplace does not respond to commands:

- Double-check the frequency, fireplace address, and remote address in your local YAML configuration.
- Make sure you uncommented all three RF settings.
- Verify that you did not accidentally reverse the fireplace and remote addresses.
- Make sure the updated firmware was successfully installed after editing the configuration.
- Verify that the antenna is securely attached.
- Try moving the ESP32 closer to the fireplace.
- Verify that the original RC400 remote still operates the fireplace normally.
- Repeat the Seek Mode discovery process if necessary.

If you can receive fireplace status updates but cannot control the fireplace, pay particular attention to the configured remote address.

### 12. Permanently install the ESP32

Once you have verified that everything works, you can disconnect the ESP32 from your computer and power it using a suitable USB power supply.

Place the device in a convenient location where it has:

- Reliable Wi-Fi connectivity
- Reliable RF communication with the fireplace
- Adequate ventilation
- A continuous source of USB power

The device does not need to be located immediately next to the fireplace. The usable distance will depend on the construction of your home, antenna placement, and other factors affecting radio reception.

Do not place the ESP32 inside the fireplace enclosure or in an area exposed to excessive heat.

Once the device is powered on, it should automatically connect to Wi-Fi and reconnect to Home Assistant.

Your computer and ESPHome Device Builder do not need to remain running.

You can now use the fireplace entities in Home Assistant dashboards, scripts, and automations, just like other Home Assistant devices.

### 🔄 Future firmware updates

One advantage of using the provided local YAML configuration is that ESPHome retrieves the RC400 project files directly from this GitHub repository.

You do not need to manually download the configuration or source code again when updates to this project are released.

To install an updated version:

1. Open ESPHome Device Builder.
2. Locate your existing RC400 device.
3. Click **Install**.
4. Select the **Wirelessly** installation option.
5. Wait for the firmware to compile, upload, and restart.

ESPHome will retrieve the updated project files according to the package refresh interval, compile the firmware, and upload it to your device.

The example configuration contains the following package refresh setting:

```yaml
refresh: 1h
```

This means ESPHome checks for updates to the GitHub package when building the firmware if the cached package has reached its refresh interval. Very recent changes to the repository may not be picked up immediately.

This setting does not automatically install firmware updates on your ESP32 every hour. You must still initiate an installation through ESPHome Device Builder.

Your local configuration and secrets file will be preserved, including:

- Wi-Fi credentials
- API encryption key
- Fireplace frequency
- Fireplace address
- Remote address
- Optional external temperature sensor configuration

You do not need to repeat the address discovery process when updating the firmware unless your fireplace's RF settings have changed.

If a future release requires changes to your local configuration, those changes will be documented in the repository.

### 💾 Back up your configuration

I recommend keeping a backup of your local RC400 YAML configuration and your ESPHome secrets file.

The local configuration contains the RF settings specific to your fireplace, while the secrets file contains the credentials required to connect the ESP32 to your network and Home Assistant.

If you ever need to replace your ESP32 hardware or reinstall ESPHome Device Builder, having these files available will allow you to rebuild the firmware without having to rediscover your fireplace's RF settings.

Store your backups securely, particularly the secrets file, and do not upload the secrets file to a public GitHub repository.

### ⚠️ A note on safety

This is an unofficial, reverse-engineered integration and is not affiliated with or endorsed by the fireplace manufacturer.

It communicates with the fireplace through its existing wireless control interface and does not require modifications to the fireplace's wiring or safety systems.

Always follow the fireplace manufacturer's operating and safety instructions.

Verify reliable operation, particularly the ability to turn the fireplace off, before creating Home Assistant automations. Wireless communications can fail, and sending a command does not necessarily guarantee that the fireplace received or acted upon it.

Do not rely on Home Assistant or this integration as a safety or emergency shutdown mechanism.

Retain your original RC400 remote and access to the manufacturer's manual controls.


# RC400 RF Protocol — Reverse Engineering Notes (from ChatGPT)

This section documents what we have learned about the IntelliFire RC400 wireless communication protocol through RF captures, packet analysis, and testing with an ESP32-S3 and SX1262 radio.

**This is an unofficial, reverse-engineered protocol description.** Some fields have been verified experimentally, while others remain hypotheses. The information may change as additional captures are analyzed.

## 1. RF Characteristics

| Parameter | Observed value |
|---|---|
| Frequency |  913.2 MHz and 916.2 MHz both observed on difference fireplaces |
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

| Device | Address |
|---|---|
| RC400 remote | `00 00 A1 AF` or '00 00 39 1B' |
| Fireplace | `15 57 FE BD` or '15 0F B0 9D' |
| Broadcast destination | `FF FF FF FF` |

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
