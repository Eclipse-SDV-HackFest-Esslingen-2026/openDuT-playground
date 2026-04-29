# Results


## CDA connection to car via openDuT
* Were able to fold mirrors from inside.  
  See videos here: https://github.com/Eclipse-SDV-HackFest-Esslingen-2026/openDuT-playground/releases/tag/video

* Initially, Pis were misconfigured.  
  → Avoidable user error: https://github.com/eclipse-opendut/opendut/issues/495

* Shortly tried to keep car alive via script → did not work.


## EDGAR lost connection due to NetBird losing session
* Happened in CDA and in local container setup.
* Re-setup of EDGAR fixes it.
* Might be due to recent inlining of NetBird process.


## RC car remote control
* Found out how to control RC car via cansend (locally).
* Connected S-CORE image to the internet.
* Failed to setup Docker on the S-CORE image.
* Were able to install EDGAR on S-CORE image natively.  
  → Need `vcan` kernel module added.  
  → Can run without SystemD, but should improve documentation.

* `raspberry-pi-wireless-bootstrap` for flashing Pi couldn't find rpi-imager AppImage in PATH, for unknown reason.

* EDGAR CAN support was broken:
  * https://github.com/eclipse-opendut/opendut/pull/494
  * CAN Sample Point read via `ip link show` does not necessarily match what we set.
    → Can put us into infinite loop.


## Pin-Implementation in UI
* Testenv Dev Mode was broken: https://github.com/eclipse-opendut/opendut/pull/493
* More details in [opendut_authupdate.md](opendut_authupdate.md).
