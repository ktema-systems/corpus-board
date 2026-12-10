---
title: "The device and the host agree"
description: >-
  A RISC-V device tier and the host write the same volume, byte for byte: 0x299bd5d0e1821fab on
  both.
ktma:
  kind: "run"
  line: "record-on-the-machine"
  products: ["Ktema"]
  platforms: ["bare-metal", "host"]
  command: "verify/device/check.sh"
  href: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-device/20261201-233400.mp4"
  poster: "/proofs/device.png"
  posterAlt: >-
    A terminal replaying the device-tier check: the scenario runs on a RISC-V board, the host
    writes the same volume, and both report the digest 0x299bd5d0e1821fab.
  video: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-device/20261201-233400.mp4"
---

The same scenario runs twice: once on a RISC-V device tier over a byte region at 0x80062000, and once on the host over a region of the same kind. The two regions are compared byte for byte, and both runs converge on the digest 0x299bd5d0e1821fab.

The check then cuts the log at every boundary the run reached and re-runs it on what a power cut would have left, and every cut has to converge. It cuts again around a ring that retires its oldest slot, and around a retirement the run drives one erase unit at a call. There is no host process in the device path and no database under either.
