# RustBus

**Secure, open bridge between industrial field devices and the internet.**

Millions of devices in factories, greenhouses and buildings still speak
Modbus over RS485. The protocol has no encryption and no authentication:
anyone on the line can read the data or inject commands. The gateways that
connect these devices to the internet are mostly closed-source boxes that
cannot be audited.

RustBus is a fully open alternative, in two parts:

1. **Bridge software (Rust).** Reads Modbus RTU over RS485 and publishes
   the data as TLS-encrypted MQTT. Device identity, signed configuration
   and signed over-the-air updates are built in from the start, not bolted
   on later.
2. **Open hardware gateway board (KiCad).** Schematics, PCB layout and
   fabrication files are open. An ESP32-class controller with a galvanically
   isolated RS485 interface. Anyone can manufacture their own board.

## Why

Small workshops, farmers, researchers and municipalities should be able to
connect field equipment to the internet without trusting a sealed box.
Auditable firmware and open hardware make the whole chain inspectable.

## Status

In design. Development starts in 2027.

## Roadmap

- [ ] Modbus RTU protocol layer in Rust + test rig
- [ ] TLS/MQTT bridge with device identity and signed configuration
- [ ] Open hardware gateway board (schematic, PCB, fabrication files)
- [ ] Signed, revertible OTA updates
- [ ] Field test, documentation, v1.0

## License

- Software: Apache-2.0
- Hardware: CERN-OHL-S-2.0
- Documentation: CC BY-SA 4.0
