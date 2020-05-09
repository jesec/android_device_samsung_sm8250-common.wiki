- [ ] NOT Verified
- [ ] ~NOT Applicable~
- [x] Verified - Compliant
- [ ] **Verified - NOT Compliant and MUST**
- [ ] *Verified - NOT Compliant but not MUST*

https://github.com/LineageOS/charter/blob/41b47565b0105be60171580afcc8195d28ff9abc/device-support-requirements.md

# Hardware Support

## Audio

- [x] All devices MUST support audio playback for media content.
- [x] Phones MUST support in-call audio.
- [x] Phones MUST support speaker audio.
- [ ] ~Tablet devices capable of in-call audio/speaker audio MUST support in-call/speaker audio.~
- [ ] Devices SHOULD support any additional audio configuration inherent to their device (eg. echo cancellation, extra mics, etc).
- [ ] **All devices MUST support any other audio output supported by their stock OS (eg. headphone jack, USB-C, BT).**
- [ ] ~All devices with FM radio capabilities in their stock OS SHOULD support FM.~

## RIL

- [x] All devices with RIL supported in their stock OS MUST support RIL for phone calls & data.
- [x] All devices with RIL supported in their stock OS MUST support emergency calling with a SIM inserted (112/911).
- [x] All devices with RIL supported in their stock OS SHOULD support emergency calling without a SIM inserted (112/911).
- [ ] ~Data-only devices (defined as devices that have a RIL but do not support telephony stack due to hardware/firmware restrictions) are EXEMPTED from phone & emergency dialing requirements.~

## Encryption

- [x] All devices that supported hardware-backed encryption on their stock OS MUST support hardware-backed encryption.
- [x] All devices that shipped stock as forceencrypt SHOULD default to forceencrypt enabled.
- [x] All devices MUST support software encryption.

## Wi-Fi

- [x] All devices with Wi-Fi supported in their stock OS MUST support Wi-Fi.
- [x] All devices with Wi-Fi MUST report same MAC address as on stock OS.
- [x] All devices with Wi-Fi hotspot capabilities MUST support Wi-Fi tethering.

## USB

- [ ] **All devices with a USB port MUST support file access via MTP.**
- [x] All devices with USB tethering supported on their stock OS MUST support USB tethering.
- [x] All devices with a USB port & Data SHOULD support USB tethering.

## GPS

- [x] All devices with GPS supported in their stock OS MUST support GPS.

## Bluetooth

- [x] All devices with Bluetooth supported in their stock OS MUST support Bluetooth.
- [x] All devices with Bluetooth MUST report same MAC address as on stock OS.
- [ ] All devices with Bluetooth SHOULD support Bluetooth tethering.
- [ ] All devices with support for Qualcomm® aptX™, aptX™ HD, or any future variant of aptX™, in stock (non-beta releases) OS SHOULD support those variant of aptX™.
- [x] All devices without support for Qualcomm® aptX™, aptX™ HD, or any future variant of aptX™ in stock (non-beta releases) OS MUST NOT support those variants of aptX™.

## Camera

- [x] All devices with Camera supported in their stock OS MUST support Camera, in both front facing and rear camera configurations.
- [ ] All devices with Dual (or more) Rear Cameras SHOULD support all rear cameras.
- [ ] All devices with Dual (or more) Front Facing Cameras SHOULD support all front cameras.
- [x] All Camera HAL versions accessible with the device's Camera HAL MUST comply with the Camera and Video Recording requirements.

## Video Recording

- [x] All devices with Video Recording supported in their stock OS MUST support Video Recording, in both front facing and rear camera configurations.

## Codecs

- [x] All devices with hardware encoding/decoding support in their stock OS MUST support hardware encoding/decoding for all non-proprietary codecs supported by their stock OS.

## Display

- [x] All devices with a built-in Display MUST support the Display at the same resolution and density as the stock OS.
- [ ] ~All devices that do not include a built-in Display MUST support Display output via the hardware’s supported outputs (eg. Android TV - HDMI).~
- [ ] ~All devices that support additional non-USB display interfaces SHOULD support those display output methods.~
- [ ] All devices that support a USB-out display in their stock OS SHOULD support this display output (eg. MHL/Miracast/OTG).
- [*] All devices that support HDR10 playback in their stock OS SHOULD support HDR10 playback.

## NFC

- [ ] **All devices with NFC supported in their stock OS MUST support NFC.**

## Fingerprint Sensor

- [x] All devices with a Fingerprint Sensor MUST support the Fingerprint Sensor if the stock OS supports it with Marshmallow or higher Android versions.
- [ ] ~All devices with a Fingerprint Sensor SHOULD support the Fingerprint Sensor if the stock OS supports it for all other Android versions.~

## IR

- [ ] ~All devices with an IR blaster SHOULD support IR blaster.~

## Accelerometer

- [x] All devices with an accelerometer MUST support the accelerometer.

## Gyroscope

- [x] All devices with a gyroscope MUST support the gyroscope.

## Proximity

- [ ] **All devices with a proximity sensor MUST support the proximity sensor.**

## Light

- [x] All devices with a light sensor MUST support the light sensor.

## Other Sensors

- [x] All other sensors supported by a device’s stock OS SHOULD be supported.

## Accessories

- [ ] All devices with proprietary accessories SHOULD support those accessories (eg. O-Click, Essential 360 Camera).

## Hardware Deviations

- [ ] **All hardware deviations from stock MUST be reported on the Wiki page for the device, with a user understandable justification.**

# Software support

## Device tree structure

- [x] Device trees MUST contain a Lineage-specific makefile with device declaration of lineage_[devicename].
- [x] Device trees MUST support a lineage.dependencies file for `breakfast` command & roomservice to be functional.
  - [x] This file MUST NOT include any dependencies outside of the "LineageOS" organization.

## Build type

- [x] All devices MUST be configured as userdebug releases.

## Kernel

- [x] All devices MUST NOT ship a prebuilt kernel.
- [x] All devices MUST NOT implement software based touchscreen wake features such as double tap to wake, swipe to wake or gestures if there is no hardware-backed support for them in the touchscreen firmware.
- [x] All devices MUST NOT implement forced fast charge over USB methods that violate the USB specifications.
- [x] All devices MUST NOT implement any form of clock manipulation (underclocking, overclocking, etc.) for any processor (CPU, GPU).
- [x] All devices MUST NOT implement any form of hardware voltage manipulation (undervolting, custom voltage tables, etc.).
- [x] All devices MUST NOT implement any form of hardware register manipulation (sound control, etc.).
- [x] All devices MUST NOT implement any form of custom KSM driver (UKSM, etc.).
- [x] All devices MUST NOT ship governors other than the ones specified in the following list:
  - [ ] ~conservative~
  - [ ] ~interactive~
  - [ ] ~ondemand~
  - [ ] ~performance~
  - [ ] ~powersave~
  - [ ] ~sched~
  - [x] schedutil
  - [ ] ~userspace~

- [x] All devices MUST NOT ship I/O schedulers other than the ones specified in the following list:
  - [ ] ~bfq~
  - [x] cfq
  - [ ] ~deadline~
  - [ ] ~noop~
  - [ ] ~row~

- [x] All devices MUST only ship hotplugging drivers provided by the OEM or SoC vendor.

## SELinux status

- [ ] **All devices MUST be configured for SELinux Enforcing.**

## Verity

- [x] All devices MUST disable verity on the system image for userdebug builds.
- [x] All devices SHOULD support verity on the vendor image.

## Updater

- [x] All devices with a shipping build of LineageOS MUST support upgrades via the native LineageOS Updater application & the recovery documented on the Wiki for that device.

## FRP

- [ ] ~All devices with stock support of Factory Reset Protection (FRP) SHOULD support FRP when Google Applications are installed by the user.~

## SafetyNet

- [x] All devices MUST NOT alter SafetyNet validation responses.

## Binder
- [x] All devices MUST use the 64-bit Binder API.

## Root (su)

- [x] All devices MUST NOT ship with su included.
- [ ] ~All devices shipping LineageOS 16.0 or earlier MUST support su installation via LineageOS provided ‘Extras’ download.~

## Non-PIE Blobs

- [x] Devices MUST NOT use non-PIE binaries.

## Proprietary files extraction

- [ ] Devices MUST have a working proprietary files extraction script in their device tree (or device tree dependencies) that reproduces an exact copy of the binaries required to build LineageOS from an existing LineageOS installation.
- [ ] Devices SHOULD use the global extraction script (located in vendor/lineage).
- [ ] If a device maintainer elects to not use the common extraction script, the maintainer MUST ensure that the Wiki page for their device has valid instructions for operating the custom extraction script.
- [ ] Devices MUST use proprietary files extracted from, in order of preference, the same device's publicly-released image, another device's publicly-released image, or some other source with appropriately transferrable use/release/dissemination rights. In the event of the last option, artifacts documenting suitable transferability of rights MUST be provided to LineageOS project leadership.
- [ ] All proprietary files lists MUST contain a short comment noting the source of any un-pinned (default) proprietary files.
- [ ] Any proprietary files not sourced from the noted default MUST be pinned in the respective proprietary files list and have a short comment noting the source of those proprietary files.

## CVE

- [x] Devices MUST support CVE patches for “high profile” exploits and vulnerabilities (if the media is reporting on it, then we must have it patched).
- [x] Devices SHOULD receive regular CVE patches to the device kernel and dependencies.

## Firmware

- [ ] **All devices MUST assert on known to be working firmware versions if some firmware versions are known to be non-working.**
- [ ] ~A/B devices are exempted from the above rule, and instead must do one of the following:~

## exFAT Support

- [x] All devices with exFAT support on stock MAY support exFAT with (and only with) a kernel based implementation.
- [ ] ~All devices without exFAT support on stock MUST NOT support exFAT.~

## Additional Features

- [ ] *All devices SHOULD support in-kernel (MDSS, MDNIE or similar) LiveDisplay colour adjustment.*

## Software Deviations

__Software deviations are defined as exemptions granted for software requirements above that worked in stock, but do not work in LineageOS.__

- [ ] ~All software deviations from other LineageOS devices of the same type MUST be approved by Directors (eg. if one wants to remove Music app, get approval).~
- [ ] ~All software deviations from other LineageOS devices of the same type MUST be reported on the Wiki page for the device, with a user understandable justification.~
- [x] Device maintainers MUST ship Jelly or another LineageOS sourced web browser.

## Vendor Images
- [ ] **All non-A/B devices relying on an OEM provided vendor partition must assert vendor image versions at flash-time.**
- [ ] ~All A/B devices with a vendor partition MUST either:~
- [x] All maintainers MUST NOT require a modified prebuilt vendor image either in their build tree, or on the Wiki.
- [x] All Treble enabled devices SHOULD verify basic hardware functionality with an AOSP GSI.

# Quality of life
## Commit Authorship

- [x] All non-original commits MUST have proper authorship attribution from the source it was taken from or adapted from.

## Copyrights

- [x] All original contributions MUST be copyrighted as “(C) [YEAR] The LineageOS Project”.
- [x] All LineageOS copyrights MUST only be additive to the copyright header.
- [x] Do not remove copyrights from CyanogenMod, Cyanogen Inc or any other upstream.

## Workflow

- [x] Force pushing branches SHOULD be avoided.
- [x] In the event of a force pushed branch, backup branches of the pre-forced HEAD MUST be made.

## GitLab Issues

- [x] Device maintainer(s) MUST have a GitLab account for bug tracking and cross-team collaboration.
- [x] Device maintainer(s) MUST routinely triage, answer and close bug reports.
- [x] Device maintainer(s) SHOULD make their GitLab name match their maintainer name as displayed on the Wiki.

## Licensing

- [x] All Kernel contributions MUST be GPLv2.
- [x] All Android contributions SHOULD be Apache 2.0 licensed.
- [x] Any contribution to an existing Apache 2.0 project MUST fall under Apache Compliance Category A.
- [x] Any contribution to an existing Apache 2.0 project MUST NOT be in Apache Compliance Category X.

## Wiki

- [ ] **All devices with a shipping build of LineageOS MUST have a Wiki page with valid installation instructions.**
- [ ] **All devices with a shipping build of LineageOS MUST document Hardware Deviations from stock capabilities.**
- [ ] **All devices with a shipping build of LineageOS MUST document Software Deviations from other LineageOS releases of the same device type.**

## Stability

- [x] Issues like the "screen of death" MUST NOT affect the device.
- [x] The device MUST NOT have abnormal battery drain.

## Recovery

- [ ] **Maintainers MUST document for users on the Wiki a valid Recovery image by which to install LineageOS zip files.**
- [ ] ~Devices that do not have traditional Recovery images MUST support & document another means of installation for LineageOS zip files.~
- [x] Maintainers wishing to ship LineageOS 17.0+ for their device MUST verify official Lineage Recovery distributions work for LineageOS installation.
- [x] Maintainers SHOULD ship Lineage recovery as the default solution for their device on the Wiki, though may provide TWRP, or any valid recovery image so long as they have valid installation instructions on the Wiki.
- [ ] ~Maintainers SHOULD verify that Teamwin Recovery Project (TWRP) official distributions work for LineageOS installation.~
- [ ] ~Failures in official TWRP recoveries SHOULD be raised with the TWRP team or remedied by the maintainer.~
