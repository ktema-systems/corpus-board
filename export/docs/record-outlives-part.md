---
title: "The record outlives the part that wrote it"
description: >-
  Four parts with nothing in common but the bytes. An STM32F7 writes six records into its own
  flash, the hub switch is turned off by hand, and the same six are read back at the same
  addresses by a RISC-V part and an Xtensa part. An ECP5 that runs none of the engine recomputes
  the value behind every identifier the writer printed.
ktma:
  id: "mcu_fpga-nucleof767_esp32c6_esp32s3_icesugarpro-record"
  line: "medium-survives-the-cut"
  order: 0
  kind: "video"
  products: ["Ktema"]
  platforms: ["bare-metal", "fpga"]
  claim: >-
    A record written on one part survives the loss of its power and is read at the same addresses
    by parts that share nothing with the writer but the bytes.
  evidence: "One take: the rail cut by hand, two readers of the same bytes, and a die that recomputes them."
  source: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/mcu_fpga-nucleof767_esp32c6_esp32s3_icesugarpro-record/20261211-233901.mp4"
  poster: "/proofs/record-outlives-part.jpg"
  posterAlt: >-
    The NUCLEO-F767ZI under its three user lights, the ESP32-C6 above it, the ESP32-S3 on the
    right and the iCESugar-Pro below it, all four lit before the switch is turned off.
  facts:
    - label: "Records written"
      value: "6, one at each point of the scenario's key space"
    - label: "Digest"
      value: "0x1a0dc56456e0d569, in the boot that wrote and in both boots that read"
    - label: "The cut"
      value: "the hub switch turned by hand; the part reports a power-on reset, not a reset line"
    - label: "Links lost at the cut"
      value: "4 of 4 on the switched hub, each observed leaving the host's bus"
    - label: "The medium"
      value: "262,144 bytes at 0x080c0000, two 128 KB sectors of the F7's first bank"
    - label: "Carrier"
      value: "262,144 bytes read out over SWD and handed on unchanged"
    - label: "Die answers"
      value: "0 on the exchanged pair and 1 on the writer's, over 120 lines"
    - label: "The two totals"
      value: "1,050,365 for both files, so a sum over the set accepts the control"
    - label: "Parts"
      value: "STM32F7 (Arm), ESP32-C6 (RISC-V), ESP32-S3 (Xtensa, on battery), ECP5-25F (no core)"
---

## What the take is

One run of one claim on four parts that were chosen for how little they share. The writer is a
NUCLEO-F767ZI running an Arm core with no operating system. Its flash holds the records, and its
own boot reads them back by address. The switch that feeds it is a hub, turned off by hand in the
middle of the take.

What comes back is read by two parts in turn, a RISC-V ESP32-C6 and an Xtensa ESP32-S3, each of
which holds nothing but the bytes the host carried. Alongside them an ECP5 on an iCESugar-Pro,
which has no core at all, recomputes the value behind every identifier the writer printed.

## What runs

The writer runs the scenario once and leaves six records in its own flash at `0x080c0000`. It then
reads them back in the same boot and reports the digest over the set. The host reads the region out
over SWD, byte for byte, and interprets nothing on the way.

The switch goes off. The writer leaves the bus, and so do the two readers and the die: the host
watches all four links disappear, which is how the take knows the cut reached every part on that
hub. When the switch comes back the writer boots and reports that it came up from a power-on reset
rather than from a reset line, which is the difference between losing the rail and being restarted.
It reads the same six records and the same digest.

## What the four parts do not share

| | NUCLEO-F767ZI | ESP32-C6 | ESP32-S3 | iCESugar-Pro |
|---|---|---|---|---|
| Core | Cortex-M7 | RISC-V RV32IMAC | Xtensa LX7 | none |
| Toolchain | thumbv7em Rust | riscv32imac Rust | esp-rs Xtensa | yosys, nextpnr |
| Erase unit | 128 KB | 4 KB | 4 KB | configuration memory |
| Load path | SWD | UART bootloader | UART bootloader | SPI configuration |

The die is the part that makes the agreement mean something. It cannot run the engine, so a match
cannot be the same code running a second time. The host divides and the die multiplies by a
reciprocal, and the two implementations share the identifiers and nothing else.

## What the readers add

Each reader is emptied and filled by the host before its boot, so the boot that follows can only
have read what this take wrote. Both report six records and the digest the writer reported. The
ESP32-S3 runs from its own battery, and the cut is the same cut: its link dies with the hub while
the part keeps running.

## The control

The die is handed the identifiers of the six records as two files. The second file has two packs
exchanged, so every line keeps its own value and the sum over the set is unchanged. Both totals are
1,050,365. The die answers 1 for the writer's file and 0 for the exchanged one, so the answer is
per value rather than per sum, which is what a checksum cannot do.

## Questions the take invites

Q. Is the engine running on the FPGA?

A. No. The die holds no core and runs none of the engine. It is handed the identifiers and a
decoder that recomputes the value behind each one, which makes it a second reader of the set.

Q. What does the cut prove that a reset does not?

A. A reset leaves the rail up, so a record held in power and a record held in flash look the same.
The cut removes the supply and the host confirms it by the part's own reset cause and by every
link on the hub leaving the bus.

Q. Why four parts instead of one?

A. Because agreement across parts that share no instruction set, no toolchain, no erase unit, and
no load path is the claim. One part reading its own bytes proves the medium; four parts reading
the same bytes proves the record.

Q. Who carried the bytes?

A. The host did, over SWD, without interpreting them. The carrier is the writer's region as it
stands, and the audit that follows reads that same file with no board in the path.

## How the take is recorded

The console is recorded from the session that ran the parts, and the film is of the same run, with
the switch turned by hand on the spoken cue. The two are joined on two anchors, so a step that runs
longer in one than the other does not move the rest. Every frame carries the take's id and the
build it was made with.
