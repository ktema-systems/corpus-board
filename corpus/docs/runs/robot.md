---
title: "The session, recorded end to end"
description: >-
  A session on the SpiderPi Pro: every command penned on the device at its own address, and read
  afterwards on a machine that never observed the robot.
ktma:
  kind: "run"
  line: "cockpit-over-the-record"
  products: ["Kletos"]
  platforms: ["host"]
  command: "demo/tools/record/robot-session.sh"
  href: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-robot/20261202-133600.mp4"
  poster: "/proofs/robot.png"
  posterAlt: >-
    A terminal driving the SpiderPi: two commands accepted with the address each was penned at, and
    a Move refused for JOINT_POWER_OFF with its own address.
  video: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-robot/20261202-133600.mp4"
---

A session on the SpiderPi Pro, a Raspberry Pi 5 with the vendor's own controller. The joint motor
power stays disconnected, so the run measures the command path and the record path rather than
locomotion.

| Command | Outcome | Address |
|---|---|---|
| `SetSonarRGB 0 0 255` | accepted | `00074f76274v05n6gx8cr4ns0pi3ru7i26p02ge6ri2o52e470a6li4sv83e` |
| `StopActionGroup` | accepted | `0007003sh10e4fg6p36ew8ft3wh1ch0aj7lm3654gn1cv8431cx1ls77e0p0` |
| `Move 1 1 0 8 3` | refused `JOINT_POWER_OFF` | `0005cu3dd06r5266ax3vh76c71p4ea2g58ce6u21246nv8am3317no6zm5g7` |

The refusal is an outcome and is recorded as one, so a robot that did nothing can be told from a
robot that was never asked. `klet-record` writes the volume beside the engine on the device, and a
copy of that volume read on a host returns the same three addresses.

## What it does not cover

The walk. With the joints unpowered the controller answers no posture, so a step has no observed
position and the record carries none. The link-cut case also waits: nothing changes while the
joints are still, so a cut accumulates no new observation. And a command refused against the
manifest reads nothing, so its record cites no observation; only a command that read the machine
carries that citation today.
