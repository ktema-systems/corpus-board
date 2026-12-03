---
title: "The engine on the robot's Pi 5"
description: >-
  The aarch64 build on the SpiderPi's own Raspberry Pi 5, used as the robot: a volume written and
  read back, the controller's battery and IMU measured, and the joint bus answering nothing while
  the rail is off.
ktma:
  kind: "run"
  line: "record-on-the-machine"
  id: "aarch64"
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

<p>
  The engine on the SpiderPi's own Raspberry Pi 5, used as the robot's brain rather than a bench
  host. The host is a plain aarch64 Debian. The controller is on and answers; the joint rail is off.
  The host run and the joint run are one page because they are one machine.
</p>

<section class="bench__fit">
  <h2>The host</h2>
  <pre><code>kleis -p /tmp/ktema-aarch64 init
ok: volume at /tmp/ktema-aarch64/.ktema, format 0.1, 0 facts

kleis -p /tmp/ktema-aarch64 write '{"schema":"klet/demo/1","machine":"spiderpi","arch":"aarch64"}'
{"ok":true,"hash":"0002kh87o2if5cg5iy3j686s4le2uq6sr2w55me3f328r3jp17h4bg1y857j"}

kleis -p /tmp/ktema-aarch64 records
{"at":...,"bytes":62,"content":"{...}","id":"0002kh87...","kind":"fact","origin":"kleis"}</code></pre>
  <p>
    The address is the one the writer computed. A reader with the volume and the specification lands
    on the same record. The <code>aarch64-unknown-linux-gnu</code> cell is a run recorded on the
    part, not under emulation.
  </p>
</section>

<section class="bench__fit">
  <h2>The controller</h2>
  <table>
    <thead>
      <tr><th>Reading</th><th>Value</th><th>Address</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>Battery</td>
        <td>12,506 mV</td>
        <td><code>0003bw6tc1xo80x1g845t8ik0n941v67b1ic3gk1l32p71zf5x34ba0du1pb</code></td>
      </tr>
      <tr>
        <td>IMU</td>
        <td>0.091, -0.070, 1.043, -1.463, -0.061, -2.317</td>
        <td><code>00134z5zi2hs0fa0dy0bi5uw7jn41x0j14yf56j0e37k14ev5jo5eq0jw60p</code></td>
      </tr>
      <tr>
        <td>Pose, commanded</td>
        <td>21=500, 22=500, 23=500, 24=500, 25=120</td>
        <td><code>0007b881a49186d0hp7ld65q5ad8608452pi3wp12n22f1y50ct2xp1g77k9</code></td>
      </tr>
    </tbody>
  </table>
  <p>
    The battery and IMU are the controller's own reports. The pose is what the controller was told,
    not what the joints did.
  </p>
</section>

<section class="bench__fit">
  <h2>The joints</h2>
  <p>
    Position, VIN, and temperature were requested for joints 21 through 25, fifteen reads in all,
    and the bus answered none of them. Every value below is <code>no answer</code>, recorded as an
    absence at its own address rather than as a zero, so an unpowered joint is distinguishable from
    a joint that was never asked.
  </p>
  <table>
    <thead>
      <tr><th>Joint</th><th>Measure</th><th>Address</th></tr>
    </thead>
    <tbody>
      <tr><td>21</td><td>position</td><td><code>00075h7yn4ge3941f64fl5de1q487c88q0c956a6y02bt5z86n28fj39k22j</code></td></tr>
      <tr><td>21</td><td>VIN</td><td><code>00025w0eu1716b35oc2k90m04qk6ew6mz8022ag1sv32q5ca2ny3x04ao424</code></td></tr>
      <tr><td>21</td><td>temperature</td><td><code>0013ad1g74i36tv6ca1dy3az7vj3v00a92t83go37i5935i40id7a10o80pe</code></td></tr>
      <tr><td>22</td><td>position</td><td><code>0003h963q1zb5hf3tx3b882e0la4640is2ud1rp5767pk7iw66q6ez5448lu</code></td></tr>
      <tr><td>22</td><td>VIN</td><td><code>00060c5gl2l08k30u40l90214ee15i6nr1x45jx3be1y97dj54o6bo8dt0rm</code></td></tr>
      <tr><td>22</td><td>temperature</td><td><code>0002pg2ah4xg1l16028bh2eu18n13a4mo2g859b1wa0695q70yg2fk3l41lx</code></td></tr>
      <tr><td>23</td><td>position</td><td><code>0005he58z4al0mk7lj0qm67r6hm2yb5q307m38k6n64q27je6jv26e0el5a5</code></td></tr>
      <tr><td>23</td><td>VIN</td><td><code>0007d18m37gh5n010r1d04dn3bu18s0tf56d79h5gl4st6t12ma3zm4kb32m</code></td></tr>
      <tr><td>23</td><td>temperature</td><td><code>0006kw38r6wf3hy8g22a52uw1kd5an0vw6vg6xf7bt1s03ar1if46h0go32r</code></td></tr>
      <tr><td>24</td><td>position</td><td><code>0011oj4la2pk6d91bu3kw63b21c5y776r61p46k2tt1mv1dd33q6ff4m95up</code></td></tr>
      <tr><td>24</td><td>VIN</td><td><code>0005j30r26j14344w90r663l6ud77x2422238if32e81l8ci4pn3tn33i4sg</code></td></tr>
      <tr><td>24</td><td>temperature</td><td><code>00049d6vd0nt5kp2cg2ca5m36yt5a41q20223x36cx58r0ux7487tj66u42c</code></td></tr>
      <tr><td>25</td><td>position</td><td><code>00000102o43a2qh0kv0kd4ap22q2d24ay1og4ug01g41t07u45486e3de010</code></td></tr>
      <tr><td>25</td><td>VIN</td><td><code>00012572b3po5v12j75vs72l3t165230a6db4og12a6e45ey6ru67u72e1h3</code></td></tr>
      <tr><td>25</td><td>temperature</td><td><code>0008e28058b82s34fh4830214ys0ky8ju3iv2gr2m456j3yo5ao2467lh6aw</code></td></tr>
    </tbody>
  </table>
  <p>
    The run is one script on the Pi. It writes each reading with <code>kleis</code>, reads the volume
    back, and prints the table above.
  </p>
</section>

<section class="bench__fit">
  <h2>What it does not cover</h2>
  <p>
    The joint rail. With the rail on, the same three reads return the position in pulse, the VIN in
    mV, and the temperature in degrees Celsius, and the record carries those values at the same
    addresses. The walk waits for the rail, and so does any claim about locomotion.
  </p>
</section>
