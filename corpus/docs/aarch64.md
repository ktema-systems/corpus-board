---
title: "The engine on a Pi 5"
description: >-
  The aarch64 build on a Raspberry Pi 5, used as a plain Linux host: a volume is initialized, a
  fact is written, and the fact is read back at the address the write computed.
ktma:
  order: 6
  line: "record-on-the-machine"
  kind: "device"
  products: ["Ktema"]
  platforms: ["host"]
  establishes: { part: aarch64, cell: hw }
  claim: >-
    On an aarch64 Linux host, the record engine initializes a volume, writes a fact, and reads it
    back at the address the write computed.
  evidence: "The engine, as the Kleis CLI carries it, on the Pi 5's own aarch64 Linux."
  source: "tools/robot.sh shell"
---

## What ran

The aarch64 build of the record engine, carried by `kleis 0.1.0`, on a Raspberry Pi 5 running its
own Debian. The machine is the robot's, used here as a host: this run moves no joint and reads no
servo.

## The run

```
kleis -p /tmp/ktema-aarch64 init
ok: volume at /tmp/ktema-aarch64/.ktema, format 0.1, 0 facts

kleis -p /tmp/ktema-aarch64 write '{"schema":"klet/demo/1","machine":"spiderpi","arch":"aarch64"}'
{"ok":true,"hash":"0002kh87o2if5cg5iy3j686s4le2uq6sr2w55me3f328r3jp17h4bg1y857j"}

kleis -p /tmp/ktema-aarch64 records
{"at":1796214374114804066,"bytes":62,"content":"{\"schema\":\"klet/demo/1\",\"machine\":\"spiderpi\",\"arch\":\"aarch64\"}","id":"0002kh87o2if5cg5iy3j686s4le2uq6sr2w55me3f328r3jp17h4bg1y857j","kind":"fact","origin":"kleis"}
```

The address is the one the writer computed. A reader with the volume and the specification lands
on the same record.

## What it covers

The `aarch64-unknown-linux-gnu` cell: a run recorded on the part, not under emulation. The record
is a host record, so the page states what the part does with no device attached.
