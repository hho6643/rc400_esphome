## File Layout

- `rc400_esphome.yaml`: RC400 radio parameters, packet handler, sensors, controls, state machine, and automations. 
- `rc400_protocol.h`, `rc400_state.h`: header files that handle transmission, state decoding, etc
- `rc400_local_example.yaml`: example **local** main ESPHome configuration. 
- `boards\xiao_esp32_sx1262.yaml`: board-specific configuration for XIAO ESP32S3 & Wio-SX1262 Kit.  If somebody else has a new kit, we can add it in.
