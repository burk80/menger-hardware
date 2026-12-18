# Menger hardware

Hardware for the Menger architecture: small FPGA cards with replaceable DDR3/DDR4 DIMMs in drive form factor (2.5 inch SO-DIMM, 3.5 inch DIMM), holding mixture-of-experts slices resident and computing in place. ATA/SATA first, NVMe later.

Design principles:
- Nothing soldered that can be a stick or a card. Replace and upgrade in parts.
- One building block first, all cards identical: 2 data DIMMs + 1 XOR parity DIMM.
- RAID-5 thinking at every level. Graceful degradation is an operating mode, not a crash.
- Self-configuring memory: SPD detection, per-channel training, mixed sticks between channels.
- Standard drive connectors, shelves, backplanes, power and cooling. The shelf does not care if it is a disk shelf or a tensor cluster.
- Firmware updates by command, never by soldering. LED per stick, SMART-style status.

Architecture and discussion: https://github.com/burk80/menger
Forum: https://github.com/burk80/menger/discussions

Status: design phase. Next steps are LiteX simulation and a used dev board (KC705/AC701 class) with one DDR3 stick. No hardware exists yet.
