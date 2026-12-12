---
title: "The record does not need the chip that wrote it."
description: >-
  Six records written into a chip's own flash, the power cut by hand, and the same six read at the
  same addresses by two chips that share nothing with the writer. No database, no filesystem, no
  server to restart.
ktma:
  id: "mcu_fpga-nucleof767_esp32c6_esp32s3_icesugarpro-record"
  line: "medium-survives-the-cut"
  order: 0
  kind: "video"
  products: ["Ktema"]
  platforms: ["bare-metal", "fpga"]
  claim: >-
    Data written into a part's own flash is read back at the same addresses by parts that share
    nothing with the writer, and nothing has to be rebuilt when the power returns.
  evidence: "One take: the rail cut by hand, two readers of the same bytes, and an FPGA that recomputes them."
  source: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/mcu_fpga-nucleof767_esp32c6_esp32s3_icesugarpro-record/20261211-233901.mp4"
  poster: "/proofs/record-outlives-part.jpg"
  posterAlt: >-
    The NUCLEO-F767ZI under its three user lights, the ESP32-C6 above it, the ESP32-S3 on the
    right and the iCESugar-Pro below it, all four lit before the switch is turned off.
  facts:
    - label: "Records written"
      value: "6, one for each point of the scenario"
    - label: "Working memory"
      value: "peak 10,800 bytes while writing, 1,472 bytes on each reading boot"
    - label: "One question"
      value: "0 to 7,200 s, five records, answered from the stored addresses"
    - label: "The cut"
      value: "the hub switch turned by hand; RCC_CSR reports a power-on reset"
    - label: "Links lost at the cut"
      value: "3 of 3 the host watched, each leaving its bus; the FPGA is on the same switch"
    - label: "Digest"
      value: "0x1a0dc56456e0d569, in the boot that wrote and in both boots that read"
    - label: "The medium"
      value: "262,144 bytes at 0x080c0000, two 128 KB sectors of the F7's first bank"
    - label: "Carrier"
      value: "262,144 bytes read out over SWD and handed on unchanged"
    - label: "FPGA answers"
      value: "0 on the exchanged pair and 1 on the writer's, over 120 lines"
    - label: "The two totals"
      value: "1,050,365 for both files, so a sum over the set accepts the control"
    - label: "Parts"
      value: "STM32F7 (Arm), ESP32-C6 (RISC-V), ESP32-S3 (Xtensa, on battery), ECP5-25F (no core)"
---

## What this shows

A machine can usually be asked what it did only while a database is running under it. The record
is a row, the question is a query, and a planner, an index, and a running process have to be
alive to answer. When the machine loses power, the answer waits for all of that to come back.

This take is of a different arrangement. Each record is written at an address that comes from the
record's own coordinates, in the part's own flash. Asking about it is reading that address, or
walking the addresses between two times. Nothing stands between the question and the bytes: no
index to look up, no filesystem to mount, no host process to restart.

Then the power is cut, by hand, in the middle of the take. The record is still there when it
returns, and the part reports the cause of its own absence: a power-on reset.

## Why that matters

- Nothing to rebuild. After the cut the writer boots and reads the same six records and the same
  digest. No index is rebuilt, and no host process is started to read a flash chip.
- No database under it. A question about a time and an origin is an address to read, or a range of
  addresses to walk, so the answer comes from the stored bytes rather than from a server.
- No card, no filesystem. The records live in the part's internal flash. There is nothing to mount
  and no removable medium to lose.
- Small enough for the edge. Writing peaked at 10,800 bytes of working memory on the part, and each
  reading boot peaked at 1,472 bytes. That footprint fits the space a microcontroller has, which
  is what puts a queryable history inside a sensor, a motor controller, or a robot instead of in a
  rack behind it.

## What the take runs

One run of one claim, on four parts chosen for how little they share. The writer is a
NUCLEO-F767ZI, an Arm core with no operating system. Its flash holds the records, and its own boot
reads them back by address. It also asks the volume a question over a time range, and gets five
records back without an index to look them up in.

The host then reads the writer's region out over SWD, byte for byte, and interprets nothing on the
way. That image is loaded into two readers in turn, a RISC-V ESP32-C6 and an Xtensa ESP32-S3, each
of which holds nothing but the bytes the host carried. Alongside them an ECP5 on an iCESugar-Pro.
The ECP5 is an FPGA: a die, the silicon itself, with no processor core. It recomputes the value
behind every identifier the writer printed.

The switch goes off. The writer leaves the bus, and so do the two readers: the host watches three
links disappear, which is how the take knows the cut reached every part on that hub. The ECP5 is on
the same switch, so its lights go out in the film, though the take does not watch its link. When the
switch comes back the writer boots, reads the same six records, and reports the same digest.

## What the four parts do not share

| | NUCLEO-F767ZI | ESP32-C6 | ESP32-S3 | iCESugar-Pro |
|---|---|---|---|---|
| Core | Cortex-M7 | RISC-V RV32IMAC | Xtensa LX7 | none |
| Toolchain | thumbv7em Rust | riscv32imac Rust | esp-rs Xtensa | yosys, nextpnr |
| Erase unit | 128 KB | 4 KB | 4 KB | configuration memory |
| Load path | SWD | UART bootloader | UART bootloader | SPI configuration |

The ECP5 is the part that makes the agreement mean something. It has no core, so a match cannot be
the same code running a second time. The host divides and the ECP5 multiplies by a reciprocal, and
the two implementations share the identifiers and nothing else.

## What the readers add

Each reader is emptied and filled by the host before its boot, so the boot that follows can only
have read what this take wrote. Both report six records and the digest the writer reported. The
ESP32-S3 runs from its own battery, and the cut is the same cut: its link dies with the hub while
the part keeps running.

## The control

The ECP5 is handed the identifiers of the six records as two files. The second file has two packs
exchanged, so every line keeps its own value and the sum over the set is unchanged. Both totals are
1,050,365. The ECP5 answers 1 for the writer's file and 0 for the exchanged one, so the answer is
per value rather than per sum, which is what a checksum cannot do. A checksum only verifies the
volume; Ktema verifies the identity of every coordinate.

## Questions the take invites

Q. Is the engine running on the FPGA?

A. No. The ECP5 holds no core and runs none of the engine. It is handed the identifiers and a
decoder that recomputes the value behind each one, which makes it a second reader of the set.

Q. What does cutting the power prove that a reset does not?

A. A reset leaves the supply up, so a record held in power and a record held in flash look the
same. The cut removes the supply, and the host confirms it twice: by the part's own reset cause,
and by every link on the hub leaving the bus.

Q. Why four parts instead of one?

A. Because agreement across parts that share no instruction set, no toolchain, no erase unit, and
no load path is the claim. One part reading its own bytes proves the medium; four parts reading
the same bytes proves the record.

Q. Who carried the bytes?

A. The host did, over SWD, without interpreting them. The readers open their own copy of the
writer's region, so the take does not claim they pulled the bytes off the writer's flash.

## How the take is recorded

The console is recorded from the session that ran the parts, and the film is of the same run, with
the switch turned off by hand on the spoken cue. The two are joined on two anchors, so a step that
runs longer in one than the other does not move the rest. Every frame carries the take's id and the
build it was made with.

## The account in writing

The bench, the reset register, the three links the host watched, and what the take does not show,
written out: [Four chips, one cut](https://blog.ktema.systems/four-chips-one-cut/).
