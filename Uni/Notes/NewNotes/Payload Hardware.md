---
tags:
  - lecture-slide
  - uni
course: Master
lecture: null
date: 2026-09-28
---

### Hardware
We need:
- Pi 5 4gb or 8gb.
- Active cooler for pi(maybe some passive air-cooling).

### Gimbal
This [Gimbal](https://www.printables.com/model/227060-raspberry-pi-hq-camera-drone-gimbal) can be used if DIY is good enough. It uses SG90 servos, which i have at home. The gimbal has been reconfigured to use dynamixel motors along with the 50mm HQ cam lens.

### Camera and Lens
- Zoom cam: [100mm telephoto lens, C-mount](https://www.berry-base.pro/en/100mm-telephoto-lens-c-mount). 100mm version is not available, so 50mm version is used as standin
- pi cam v2.1 Rhino detection.
- pi cam HQ. Rhino RE-ID.

### Powertronics
A battery of ample size is needed to power the closed payload system. A battery shield can be mounted with the battery to enable external power for charging: This could be output power from Guys drone as an example, thus providing even higher up time.
Battery should be able to power the cam, pi and the motors which needs 5V.
This [battery shield](https://ebits.dk/en/products/18650-lithium-battery-shield-mobile-power-bank-esp32?variant=52202974773571) could be used for powering the payload. 2 18650 $3500[mAh]$ lithium cell batteries could provide $7000[mAh]$ of power.
### Telemetry 
This kind of telemetry will not be used in the project as 5G proved to be much simpler and robust a long range.
For image telemetry, this [drone-kit](https://hobbywireless.com/58-ghz-receiver-transmitter-set-c-179_117_7_174/fpv584-58-ghz-400mw-plug-play-fpv-system-f-band-p-825.html) could be useful. Instead, [OpenHD](https://github.com/OpenHD/OpenHD) which is an open source project could be used. MQTT and meshtastic is not suitable for this project as Mesh priornitices long range over throughput and MQTT is application layer messaging so sending states or value updates, not video feed.

The Wifi adapter used could be the ASUS AC56.

After looking, WFB-NG is gonna be a more fitting setup as it fits well on raspberry and with our receive only ground station.

These papers can prove useful:

[5G Aero: A Prototyping Platform for Evaluating
Aerial 5G Communications](https://www.researchgate.net/profile/Matteo-Bordin-2/publication/392561136_5G_Aero_A_Prototyping_Platform_for_Evaluating_Aerial_5G_Communications/links/69cff94760c0371a60f5c180/5G-Aero-A-Prototyping-Platform-for-Evaluating-Aerial-5G-Communications.pdf)

[Enabling Beyond-Visual-Line-of-Sight Drones Operation Over Open RAN 5G Networks With Slicing](https://ieeexplore.ieee.org/abstract/document/10578056)

[An Investigation of 5G, LTE, LTE-M and NB-IoT Coverage for Drone Communication Above 450 Feet](https://ieeexplore-ieee-org.proxy1-bib.sdu.dk/stamp/stamp.jsp?tp=&arnumber=10195446)
#### Ground Station
The ground station could be using a [14dB Directional](https://www.aliexpress.com/item/1005002007469173.html) antenna for RX connected to the [BL-M8812EU2](https://www.aliexpress.com/item/1005007386940533.html?cn=e-c&aff_fcid=c17dec0d6db649df998a251cf12683a0-1741439858818-03617-_ol0Mdtc&aff_fsk=_ol0Mdtc&aff_platform=api-new-link-generate&aff_trace_key=c17dec0d6db649df998a251cf12683a0-1741439858818-03617-_ol0Mdtc&afSmartRedirect=y&gatewayAdapt=esp2glo) wifi module.
#### Air Point
The payload will be using the ASUS AC56 usb wifi adapter for TX.

The asus dongle might need a patch to function properly [link](https://github.com/svpcom/wfb-ng/wiki/WiFi-hardware). It might also be useful to look at the wfb [setup](https://github.com/svpcom/wfb-ng/wiki/Setup-HOWTO).

This could be a bitrate when [FEC](https://www.geeksforgeeks.org/computer-networks/forward-error-correction-in-computer-networks/) is in use.

![[Pasted image 20261019141852.png]]

### 5G telemetry
Safaricom mobile seems to have 4G+ coverage over some conservancies. Ol Pejeta Conservation seems to have great 5G coverage from user experience as can also be seen in the image below and is explored further in [[Long range drone telemetry]]:

![[Pasted image 20261113132337.png|984]]


