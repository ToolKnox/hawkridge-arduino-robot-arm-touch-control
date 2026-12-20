# Arduino Robot Arm with Bluetooth Touch App

![Photo of the finished robot arm: yellow printed base, joints and gripper on aluminium square tube with black servos, on a wooden board next to the grey junction box](images/cover.jpg)

A desktop robot arm you drive from a phone. Five MG996R servos turn the base, shoulder, elbow, wrist rotation and wrist angle, and a metal-gear micro servo opens the gripper. The joints are 3D printed and the arm itself is 25 mm square aluminium tube. An Android touch app talks to an Arduino Uno over an HC-05 Bluetooth module: hold an arrow to move a joint, save positions, then press play and the arm repeats them in a loop at the speed you set. Everything runs from one 5 V plug-in adapter.

Remix of [Arduino Robotic Arm Controlled by Touch Interface](https://www.instructables.com/Arduino-Robotic-Arm-Controlled-by-Touch-Interface/) by Maurizio Miscio, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The sketch the guide flashes is `firmware/robot_arm_touch/robot_arm_touch.ino`, a Hawkridge copy of the original sketch with end stops at 0 and 180 degrees and a 50-position cap (same CC BY-NC-SA 4.0 licence). It compiles for the Arduino Uno with the built-in Servo and SoftwareSerial libraries, but Hawkridge has not run it on a physical build. The original sketch and the Android app are in `source/upstream/files/`, unchanged. The 13 print files are in `print-files/`.

### 1. How it works

The arm has six joints. Five MG996R servos turn the base, the shoulder, the elbow, the wrist rotation and the wrist angle, and a metal-gear micro servo (MG90S) opens and closes the gripper. The arm itself is 25 x 25 mm aluminium square tube; printed adapters hold each servo inside the tube so its output hub comes out through a hole in the side.

An Arduino Uno drives all six servos. An Android app sends one-byte commands over Bluetooth to an HC-05 module on the Uno: while you hold an arrow, the joint moves one degree per step; when you let go, it stops. SALVA (save) stores the current position of every joint, up to 50 positions. AVVIA (start) plays the saved positions in a loop, PAUSA pauses, and RESETTA, tapped while the loop plays, stops it and clears the list. A slider sets the speed.

Everything runs from one 5 V 10 A plug-in adapter. The servos and the Uno share the 5 V supply and a common ground; a 2200 uF capacitor across the supply catches the dips when the arm lifts.

### 2. Upload the sketch and install the app

This repository has two copies of the sketch: the original (`source/upstream/files/sketch_jul13a.ino`) and a Hawkridge copy (`firmware/robot_arm_touch/robot_arm_touch.ino`). Use the Hawkridge copy. It is the original with two changes: a joint stops at 0 or 180 degrees while you hold an arrow (in the original the position kept counting past the end and, after a long press, the joint could jump to the opposite end), and SALVA stops at 50 positions instead of writing past the end of its list. The commands and pins are the same. The Hawkridge copy is compile-tested and host-tested only; it has not been run on a physical build.

1. Install the Arduino IDE 2 and open `robot_arm_touch.ino`. It uses the Servo and SoftwareSerial libraries that come with the IDE.
2. Select Tools > Board > Arduino Uno and the USB port, then upload. Do this before the 5 V adapter is wired, and later always unplug the adapter while the USB cable is connected.
3. Copy `Firmware_app_Braccio_Robotico.apk` from this repository (`source/upstream/files/`) to an Android phone or tablet and open it. Android asks you to allow installs from that source; allow it once. The app is built for Android 2.1 and newer (target API 30), so current phones install it.
4. Pair the HC-05 in the phone's Bluetooth settings once the arm is wired (section 10). The usual PIN is 1234 or 0000.

The app screen is in Italian:

| App label | Meaning |
|---|---|
| Connetti / Disconnetti | Connect / disconnect (pick the HC-05 from the list) |
| Collegato / Non collegato | Connected / not connected |
| SALVA | Save the current position of all joints |
| AVVIA / PAUSA | Play the saved positions in a loop / pause |
| RESETTA | While playing: stop the loop and clear the saved positions |
| Posizioni salvate | Number of saved positions |
| PINZA | Gripper |
| ANGOLAZIONE POLSO | Wrist angle |
| ROTAZIONE POLSO | Wrist rotation |
| GOMITO | Elbow |
| SPALLA | Shoulder |
| BASE ROTANTE | Rotating base |
| VELOCITA' | Speed slider |

### 3. Print the parts and cut the tube

Print in PLA at 0.2 mm layers with 3 walls and 20-30 % infill. The bases print upright on their flat bottoms; the adapters and gripper parts print flat. One 1 kg spool is plenty.

| Part | Qty |
|---|---|
| Fixed Base | 1 |
| Rotating Base | 1 |
| Motors Adapter | 6 |
| Wrist Rotation Adapter | 1 |
| Wrist Rotation Motor Adapter | 1 |
| Motor Side Wrist Rotation Adapter | 1 |
| Gripper pt1 (base) | 1 |
| Gripper pt2 and pt3 (gears) | 1 each |
| Gripper pt4 (links) | 4 |
| Gripper pt5 (fingers) | 2 |
| Cup (tube end cap) | 4 |
| Cup with hole (end cap with cable hole) | 1 |

Cut the 25 x 25 x 1.5 mm tube with a hacksaw and file the ends square. The lengths come from the original CAD model:

| Piece | Length | Holds |
|---|---|---|
| Base stub | 68 mm | sits in the rotating base, carries the shoulder hub |
| Upper arm | 170 mm | shoulder servo at the bottom, elbow servo at the top |
| Forearm | 165 mm | elbow hub at one end, wrist rotation servo at the other (two walls cut away there) |
| Wrist piece | 70 mm | wrist angle servo; the gripper sits on its hub |

The tube must be metric 25 mm: the printed sleeves and caps are drawn for 25.0 mm and 1 in (25.4 mm) tube does not fit them.

For each servo that sits inside a tube (shoulder, elbow, wrist angle):

1. Mark where the servo body sits. Cut a rectangular window in one side wall so the back of the servo body can stick out of the tube, the same way the original does.
2. On the opposite wall, drill a 22 mm hole (the inside width of the tube) for the servo output hub with a step drill bit (7/8 in step).
3. Slide the servo in with its two Motors Adapters and drill 3.5 mm holes through both tube walls at the adapter holes. A paper template of the hole pattern is in this repository (`source/upstream/files/Dima fori braccio.dwg`).

### 4. Build the gripper

1. Before you fit any gear, centre the MG90S: power the servo on the Uno once (signal on D10) and let the sketch drive it to 90 degrees, or turn the output gently by hand to the middle of its travel.
2. Screw the MG90S into Gripper pt1 with the two screws that come with the servo (2 mm holes).
3. Fit the two gears (pt2 on the servo spline, pt3 on its pivot), the four links (pt4) and the two fingers (pt5) with M3 x 20 screws and nyloc nuts. Tighten each nut until the joint is snug, then back off until it moves freely.
4. Check by hand that the fingers open and close without binding before you go on.

### 5. Wrist

1. Fit the wrist angle MG996R into the 70 mm wrist piece between two Motors Adapters, hub through the 22 mm hole. Screw the servo flanges to the adapters with the servo's own screws or M3 x 10 self-tapping screws (2.5 mm holes), then bolt each adapter through the tube with an M3 x 30 screw and nut.
2. Screw the gripper base to the round horn of the wrist angle servo with the horn screws that come with the servo.
3. At the wrist end of the 165 mm forearm, cut away two opposite walls for about 40 mm so that two parallel strips remain. Screw the wrist rotation MG996R into the Wrist Rotation Motor Adapter with four M3 x 12 screws and nuts, slide the adapter between the two strips with the servo hub pointing out along the arm (towards the gripper), and bolt it through both strips with two M3 x 30 screws.
4. Screw the Motor Side Wrist Rotation Adapter to the round horn of the wrist rotation servo and push the open end of the wrist piece into it. The Wrist Rotation Adapter is a trim ring between the two that only changes the look from square to round; you can leave it out.

### 6. Elbow and upper arm

1. Fit the elbow MG996R in the top end of the upper arm between two Motors Adapters, the same way as the wrist angle servo, with its hub through the 22 mm hole.
2. Screw the round horn of the elbow servo to the side of the forearm. Drill four small holes in the forearm wall for the horn screws, and larger holes in the opposite wall so the screwdriver can reach them.
3. Fit the shoulder MG996R in the bottom end of the upper arm the same way.
4. Run the servo leads along the tubes with cable ties. Add 30 cm extension leads to the gripper, wrist and elbow servos so every lead reaches the junction box.

### 7. Junction box and power

1. Drill the box wall for the DC jack and the 12 mm reset button with the step drill bit. The jack has an M11 thread: drill the 3/8 in step, then ease the bit a little into the next step until the thread just passes (about 11 mm). Drill a cable hole on the side that faces the arm.
2. Fit the jack from outside with its leads inside the box, fit the button, and tighten both nuts. The jack and its 20 AWG leads are rated 10 A, which covers the 10 A adapter.
3. Before anything else is connected, plug in the 5 V adapter and measure the jack with a multimeter: you should read about 5 V with the centre pin positive. Never use a supply above 7.2 V: that is the servos' limit.

### 8. Shoulder, base and board

1. Bolt the 68 mm base stub into the Rotating Base with three M3 x 30 screws (nuts in the hex pockets). Screw the round horn of the shoulder servo to the base stub.
2. Screw the base MG996R into the Fixed Base pocket with four M3 x 12 screws and nuts, and screw its round horn to the Rotating Base. The rotating base should turn on the fixed base without rubbing.
3. Screw the Fixed Base to the wooden board through its flange holes with #6 x 1/2 in wood screws. Place the junction box next to it.
4. Fit an M3 x 30 bolt across the upper arm a little above the shoulder hub and loop heavy rubber bands from it to the rotating base. They carry part of the arm's weight so the shoulder servo does not have to.
5. Push the printed caps into the open tube ends; the cap with the hole goes where the leads come out.

### 9. Wiring

All grounds must be joined. Use one lever connector for 5 V and one for GND. Solder the capacitor, the two divider resistors, the button wires and the Uno power leads, and cover each joint with heat-shrink; the jack leads and servo wires go straight into the lever connectors.

| From | To | Note |
|---|---|---|
| DC jack red lead (+) | 5 V lever connector | 20 AWG lead fitted to the jack |
| DC jack black lead (-) | GND lever connector | |
| 5 V connector | Uno 5V pin | the adapter powers the Uno too |
| GND connector | Uno GND pin | |
| 2200 uF capacitor | 5 V and GND connectors | stripe (negative) to GND |
| Every servo red wire | 5 V connector | |
| Every servo brown or black wire | GND connector | |
| Base servo signal | Uno D5 | |
| Shoulder servo signal | Uno D6 | |
| Elbow servo signal | Uno D7 | |
| Wrist rotation servo signal | Uno D8 | |
| Wrist angle servo signal | Uno D9 | |
| Gripper servo signal | Uno D10 | |
| HC-05 VCC / GND | Uno 5V / GND | |
| HC-05 TXD | Uno D3 | |
| Uno D4 | 1 k resistor, then HC-05 RXD | 2 k resistor from HC-05 RXD to GND |
| Reset button | Uno RESET and GND | |

The 1 k / 2 k divider drops the Uno's 5 V signal to about 3.3 V for the HC-05 input.

### 10. First power-up and app controls

1. Unplug the USB cable. Hold the arm by hand and plug in the 5 V adapter: every servo goes to 90 degrees at once, so keep hands and objects clear.
2. Pair the HC-05 on the phone, open the app, tap Connetti and pick the HC-05. The label turns to Collegato.
3. Hold the arrows to move each joint a little in both directions. If a joint moves the wrong way for its arrow, that is only a matter of how the servo is mounted; the arm still works.
4. Set the speed with the slider: to the right is faster.
5. To record a motion: move the arm to a position, tap SALVA, move to the next one, tap SALVA, and so on. Tap AVVIA to play the positions in a loop, PAUSA to hold, RESETTA to stop and clear. Save at least two positions before you tap AVVIA. To clear the list when the arm is not playing, press the reset button on the box: RESETTA only clears while the loop plays, even though the app counter goes back to 0.

### 11. Troubleshooting

- The Uno resets or the servos twitch when the arm lifts: the supply sags. Check the capacitor, use short thick 5 V and GND leads, and add rubber bands at the shoulder.
- The app does not list the HC-05: pair it first in the phone's Bluetooth settings.
- The app connects but nothing moves: check HC-05 TXD to D3 and the divider from D4 to RXD, and that the HC-05 baud rate is 9600 (the default).
- A joint stops before its end: the servo reached 0 or 180 degrees. Turn the horn one spline on the hub to move its range.
- The arm stops answering after AVVIA: fewer than two positions were saved. Press the reset button on the box, save two or more positions, then tap AVVIA.
- Upload fails: unplug the HC-05 or check that the right board and port are selected; the HC-05 uses D3/D4, not the USB pins.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-arduino-robot-arm-touch-control/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=arduino-robot-arm-touch-control)
- [Bill of Material (PDF)](docs/Arduino%20Robot%20Arm%20with%20Bluetooth%20Touch%20App%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Arduino%20Robot%20Arm%20with%20Bluetooth%20Touch%20App%20-%20Build%20Guide.pdf)

## Repository contents

- `firmware/robot_arm_touch/` - the Hawkridge copy of the Arduino sketch the guide flashes (joints stop at 0 and 180 degrees, SALVA stops at 50 positions), CC BY-NC-SA 4.0.
- `print-files/` - the 13 print files (STL) this build uses: fixed and rotating base, servo adapters, wrist adapters, the five gripper parts and the tube end caps, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2022-07-14`): in `files/` the STL files, the Arduino sketch `sketch_jul13a.ino` (and the same code as `programma in testo.txt`), the Android app `Firmware_app_Braccio_Robotico.apk`, the hole template `Dima fori braccio.dwg` and the Fritzing wiring file `Schema braccio robotico.fzz`; the author's step photos in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Maurizio Miscio, Arduino Robotic Arm Controlled by Touch Interface - https://www.instructables.com/Arduino-Robotic-Arm-Controlled-by-Touch-Interface/ (Instructable `Instructable, published 2022-07-14`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, hole template, Fritzing wiring file, Arduino sketch, Android app and photos were published by Maurizio Miscio under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix, including the modified sketch in `firmware/`, is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a Bill of Material with US-available parts and every screw size named (M3 x 30 tube bolts, M3 x 20 gripper pivots with lock nuts, M3 x 12 servo screws, M3 self-tapping and #6 wood screws), a tube cut list taken from the original CAD, one 5 V 10 A plug-in adapter with a 10 A panel jack, an English key to the Italian app screen, a wiring table, a rewritten build guide, and a copy of the sketch in `firmware/` that stops each joint at its end instead of jumping and caps SALVA at 50 positions (compile- and host-tested, not yet run on a physical build). Print files, the original sketch and the Android app unchanged.
