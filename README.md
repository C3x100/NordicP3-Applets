# NordicP3 Companion

A small Windows program that reads the automatic gearbox module (the TF-80SC TCM) and the instrument cluster of a
Volvo P3 car (S80, V70, XC70, XC60, S60 or V60) and saves them as a submission, so support for that software can be
added to NordicP3. **It only reads: nothing in the car is changed.** It has no write or erase code in it at all.

## Download

[**NordicP3Companion.exe**](https://github.com/C3x100/NordicP3-Applets/releases/latest/download/NordicP3Companion.exe) (about 65 MB),
from the [latest release](https://github.com/C3x100/NordicP3-Applets/releases/latest), which also has a zip with a short how-to.
It's one self-contained file: no install, nothing else to download. The version shows in the window's header.

## You need

- A Windows PC.
- A J2534 interface (DiCE, Mongoose or similar) with its driver installed.
- Engine off, ignition on. A battery charger connected if you have one.

## How to use it

1. Plug the interface into the car's OBD socket and into the PC.
2. Double-click `NordicP3Companion.exe`. If Windows warns about an unrecognised app, click **More info**, then
   **Run anyway**.
3. Click **Connect**. Your VIN and the gearbox module's numbers appear.
4. Under **Your Car**, pick or type your model and engine.
5. Click **Read Modules** and wait (about three or four minutes). The cluster's display goes dark for a while and
   comes back by itself. Don't unplug anything until it says it's done. Only the two-dial clusters are read: a later
   digital (TFT) cluster is left alone.
6. Optional: click **Record CAN** and follow the steps it shows (press the brake, move the lever, roll the
   thumbwheel), with the car parked the whole time. It takes about five minutes, and you can
   skip it.
7. Click **Save Submission**. A zip file appears on your Desktop. Click **Send Now** to send it in. No internet at the
   car? Click **Not Now**, and at home open the program again and click **Send Submission**; the interface isn't needed
   for that. Nothing is sent until you click it. If it can't be sent, upload the file here instead:
   https://nordcarolina.com/nordicp3-submissions

If the read doesn't work, save the submission anyway: the module's numbers alone help.

## What a submission holds

The TCM's memory (`tcm.bin`), the cluster's (`dim.bin`, `dim.eeprom.bin`), the CAN recording if you made one (`can.log`, `can.json`), a `submission.json` with the VIN, model year, model and engine you chose, the module
numbers read from the ECM, TCM and CEM and the image's checksums, and the program's log. It holds your VIN, the modules'
serial numbers and the odometer, so send it only with the program or through the submissions page.

## Supported modules

[**Which modules and software numbers NordicP3 knows**](https://modules.nordcarolina.com/), with the
features it offers for each, coloured by how far they've been tested: green tested and working in a car, orange lightly
tested (on the bench, or in one or two cars), red untested. There's a page for the gearbox (TCM), the engine (ECM)
and the instrument cluster (DIM), and each is searchable. The pages are in the `web/` folder and
are updated with every release.

## Updates

Each new version is a [release](https://github.com/C3x100/NordicP3-Applets/releases), with notes on what changed. The
download link above always gives the latest.
