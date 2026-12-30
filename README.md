# EFI-ThinkPad-P14s-1 (Beta)

macOS Sequoia 15.8.5 on ThinkPad P14s Gen 1 20S5-01100

### Device information

#### Required
If you don't have the same devices, DON'T USE THIS!!! It won't boot (shocking) 

* i7-10610U @ 1.80 GHz (comes with Intel UHD Graphics 620)
* Intel Wi-Fi 6 AX201 M.2
* Original 1920x1080 display

#### Optional / personal
* 32GB DDR4 RAM (doesn't matter, mine is 16GB 2400MHz (expansion) + 16GB 3200MHz (soldered))
* 1 TB NVME M.2 2280 SSD Gen 3 (Mine is OEM from Samsung)
* nVidia Quadro P520 Laptop 2GB VRAM

### Working (tested)

* Battery percentage (VirtualSMC.kext, SMCBatteryManager.kext)
* CPU, RAM recognised (Not much to say here)
* CPU power management (CPUFriend, CPUFriendDataProvider.kext)
* Display (Not much to say here)
* Keyboard, trackpad (VoodooPS2, VoodooSMBus, VooDooRMI.kext)
* WiFi (laobamac Airportitlwm.kext)
* Audio
* Camera (low resolution)

### Untested/partial

* Graphics acceleration (UHD 620)
* Disabling dGPU (still drains some power)
* All USB-A ports work, all USB-C ports work (no Thunderbolt)
* Absolutely horrible battery life (~1h50m)

### Not working

* Thunderbolt ports
* External HDMI output (likely also issue with iGPU)
* Touchscreen
* Bluetooth (can't discover devices)