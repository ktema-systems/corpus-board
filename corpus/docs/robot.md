---
title: "The session, recorded end to end"
description: >-
  A session on the SpiderPi Pro: every command penned on the device at its own address, and read
  afterwards on a machine that never observed the robot.
ktma:
  order: 18
  line: "cockpit-over-the-record"
  kind: "device"
  products: ["Kletos"]
  platforms: ["host"]
  claim: >-
    Every command a session issues is penned at an address, refused or accepted, and a machine that
    never met the robot reads them back.
  evidence: "The device's own volume, copied and read on a host."
  source: "tools/robot.sh"
---

## What ran

A session on the SpiderPi Pro, a Raspberry Pi 5 with the vendor's own controller. The joint motor
power stays disconnected, so the run measures the command path and the record path rather than
locomotion.

## The session

| Command | Outcome | Address |
|---|---|---|
| `SetSonarRGB 0 0 255` | accepted | `0001927yc6sd1n15r629q1u710i3dg6m403y28l8l103o3b02qe59t3xu430` |
| `StopActionGroup` | accepted | `00087c83z67o5i05o45tg4rh02c06l4ob2ct33h8k47vj0iz1j00ju2cp0zj` |
| `Move 1 1 0 8 3` | refused `JOINT_POWER_OFF` | `00026y43h7i417j1jc3a463s8gw5w33ur8l306g0lq1lu71x3f65ow09u4mz` |

The refusal is an outcome and is recorded as one, so a robot that did nothing can be told from a
robot that was never asked.

## The volume

`klet-record` writes the volume beside the engine on the device. The session left twenty records:
the commands above, and one observation that states the joints are unpowered. The observation is
content-addressed, so an idle robot writes nothing.

## The read

```
klet records --volume .robot-volume --bin kleis --from 17 --limit 3
{"records":[{"at":1796213868044411817,"bytes":132,"content":"{...SetSonarRGB...}","kind":"fact","label":"0001927y..."},
            {"at":1796213868566678196,"bytes":119,"content":"{...StopActionGroup...}","kind":"fact","label":"00087c83..."},
            {"at":1796213868773088166,"bytes":151,"content":"{...Move refused...}","kind":"fact","label":"00026y43..."}],
 "total":20}
```

The volume was copied off the robot first. The process that read it never observed the machine,
which is what an audit does.

## What it does not cover

The walk. With the joints unpowered the controller answers no posture, so a step has no observed
position and the record carries none. The link-cut case also waits: nothing changes while the
joints are still, so a cut accumulates no new observation. And a command refused against the
manifest reads nothing, so its record cites no observation; only a command that read the machine
carries that citation today.
