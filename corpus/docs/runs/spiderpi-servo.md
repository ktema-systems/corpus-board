---
title: "The joints, read on the machine"
description: >-
  The SpiderPi's controller and joint bus, read on its own aarch64 Raspberry Pi 5: the battery and
  IMU measured, a pose commanded, and the joint feedback absent because the rail is off.
ktma:
  kind: "run"
  line: "servo-telemetry-on-the-machine"
  products: ["Ktema"]
  platforms: ["host"]
  command: "demo/tools/record/robot-session.sh"
  href: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-robot/20261203-1319.mp4"
  poster: "/proofs/robot-servo.png"
  posterAlt: >-
    A terminal on the Pi: the host line, the battery and IMU measured, the pose command, and fifteen
    joint reads marked no answer with their addresses.
  video: "https://pub-836aff2583c345ec8edfbd9fc6083ef0.r2.dev/demo/run-robot/20261203-1319.mp4"
---

The engine on the SpiderPi's own Raspberry Pi 5, used as the robot's brain rather than a bench
host. The controller is on and answers; the joint rail is off. The two are different questions, and
the run records them separately.

| Reading | Value | Address |
|---|---|---|
| Battery | 12,506 mV | `0003bw6tc1xo80x1g845t8ik0n941v67b1ic3gk1l32p71zf5x34ba0du1pb` |
| IMU, ax ay az gx gy gz | 0.091, -0.070, 1.043, -1.463, -0.061, -2.317 | `00134z5zi2hs0fa0dy0bi5uw7jn41x0j14yf56j0e37k14ev5jo5eq0jw60p` |
| Pose, commanded | 21=500, 22=500, 23=500, 24=500, 25=120 | `0007b881a49186d0hp7ld65q5ad8608452pi3wp12n22f1y50ct2xp1g77k9` |

The joint reads are the third kind. Position, VIN, and temperature were requested for joints 21
through 25, fifteen reads in all, and the bus answered none of them. Each absence is recorded as an
absence at its own address, not as a zero, so an unpowered joint is distinguishable from a joint
that was never asked.

| Joint | Position | VIN | Temperature |
|---|---|---|---|
| 21 | `00075h7yn4ge3941f64fl5de1q487c88q0c956a6y02bt5z86n28fj39k22j` | `00025w0eu1716b35oc2k90m04qk6ew6mz8022ag1sv32q5ca2ny3x04ao424` | `0013ad1g74i36tv6ca1dy3az7vj3v00a92t83go37i5935i40id7a10o80pe` |
| 22 | `0003h963q1zb5hf3tx3b882e0la4640is2ud1rp5767pk7iw66q6ez5448lu` | `00060c5gl2l08k30u40l90214ee15i6nr1x45jx3be1y97dj54o6bo8dt0rm` | `0002pg2ah4xg1l16028bh2eu18n13a4mo2g859b1wa0695q70yg2fk3l41lx` |
| 23 | `0005he58z4al0mk7lj0qm67r6hm2yb5q307m38k6n64q27je6jv26e0el5a5` | `0007d18m37gh5n010r1d04dn3bu18s0tf56d79h5gl4st6t12ma3zm4kb32m` | `0006kw38r6wf3hy8g22a52uw1kd5an0vw6vg6xf7bt1s03ar1if46h0go32r` |
| 24 | `0011oj4la2pk6d91bu3kw63b21c5y776r61p46k2tt1mv1dd33q6ff4m95up` | `0005j30r26j14344w90r663l6ud77x2422238if32e81l8ci4pn3tn33i4sg` | `00049d6vd0nt5kp2cg2ca5m36yt5a41q20223x36cx58r0ux7487tj66u42c` |
| 25 | `00000102o43a2qh0kv0kd4ap22q2d24ay1og4ug01g41t07u45486e3de010` | `00012572b3po5v12j75vs72l3t165230a6db4og12a6e45ey6ru67u72e1h3` | `0008e28058b82s34fh4830214ys0ky8ju3iv2gr2m456j3yo5ao2467lh6aw` |

The run is one script on the Pi:

```
KLEIS=/home/pi/klet/kleis \
SDK_DIR=/home/pi/spiderpi/spiderpi_sdk/common_sdk/common \
demo/tools/record/robot-session.sh
```

It writes each reading with `kleis`, reads the volume back, and prints the table above. The battery
and IMU are the controller's own reports. The pose is what the controller was told. The joint reads
are what the bus returned, which is nothing while the rail is off.

## What it does not cover

The joint rail. With the rail on, the same three reads return the position in pulse, the VIN in mV,
and the temperature in °C, and the record carries those values at the same addresses. The walk waits
for the rail, and so does any claim about locomotion.
