---
title: "The engine on a Pi 5"
description: >-
  The aarch64 build on a Raspberry Pi 5, used as a plain Linux host: a volume is initialized, a
  fact is written, and the fact is read back at the address the write computed.
ktma:
  kind: "run"
  line: "record-on-the-machine"
  products: ["Ktema"]
  platforms: ["host"]
  command: "demo/tools/record/aarch64-host.sh"
  href: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-aarch64/20261202-133500.mp4"
  poster: "/proofs/aarch64.png"
  posterAlt: >-
    A terminal on the Pi 5: the volume initialized at format 0.1, a fact written with its address,
    and the same fact read back under that address.
  video: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-aarch64/20261202-133500.mp4"
---

The aarch64 build of the record engine, carried by `kleis 0.1.0`, on a Raspberry Pi 5 running its
own Debian. The machine is the robot's, used here as a host: this run moves no joint and reads no
servo.

```
kleis -p /tmp/ktema-aarch64 init
ok: volume at /tmp/ktema-aarch64/.ktema, format 0.1, 0 facts

kleis -p /tmp/ktema-aarch64 write '{"schema":"klet/demo/1","machine":"spiderpi","arch":"aarch64"}'
{"ok":true,"hash":"0002kh87o2if5cg5iy3j686s4le2uq6sr2w55me3f328r3jp17h4bg1y857j"}

kleis -p /tmp/ktema-aarch64 records
{"at":...,"bytes":62,"content":"{...}","id":"0002kh87...","kind":"fact","origin":"kleis"}
```

The address is the one the writer computed. A reader with the volume and the specification lands
on the same record. The `aarch64-unknown-linux-gnu` cell is a run recorded on the part, not under
emulation.
