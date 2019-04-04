# Valetudo
This guide will take you through the required steps to install the latest version of valetudo onto your rooted Roborock Vacuum. Please note that these instructions may or may not apply to any other version than the latest version of Valetudo.

**Currently, the following devices are supported:**
* Xiaomi Vacuum Gen1
* Roborock Vacuum Gen2 S50/S51/S55

## Introduction
Before we get to how it's done lets first take a second and talk about how it even works.
There are two Interfaces to control the robot. Both are utilizing the *miio protocol*.

#### The local Interface
This is the interface used by the Mobile app to directly talk to the robot if it's on the same network. It is also used to initially connect the robot to a Wifi Access Point since there are no input devices on the robot to enter Wifi or Xiaomi Account credentials. This process is called *provisioning*.

Authentication is done via a *token* which on unprovisioned robots is available by simply asking for it.
After a reboot, the unprovisioned robot opens up an unencrypted Wifi Access Point where the user can aquire said token and configure wifi credentials. As a security measure, this Wifi Access Point will vanish 30 Minutes after reboot so if you can't find it try rebooting the device.
It's always possible to unprovision the robot by shortly pressing the reset button. Then, your token will be available again.

#### The Cloud Interface
As soon as the robot is connected to a Wi-Fi Access Point, it tries to connect its cloud servers. Communication is encrypted via a *Pre-shared Key which is programmed at the factory*. There's also a unique Device ID called *did* to uniquely identify the robot.

### How Valetudo works
Valetudo (currently) uses both previously described interfaces to control the robot. To be able to use the cloud interface, traffic is redirected to Valetudo which pretends to be the official cloud all while running on the robot itself. Since *Roborock* implemented some countermeasures against this, it is required to utilize the robots firewall to pretend that Valetudo is the official cloud. This may or may not change in the future if someone finds a better way.

### How the installation works
*Roborock* uses encrypted but unsigned fimware images. The encryption key however was found by Security/IoT Researcher Dennis Giese, which enables us to build custom firmware images for this device and just flash them via the official firmware upgrade interface.
Basically we're just adding another service to the robots OS. No magic here.

## Prerequisites
Since we don't have a license to redistribute modified firmware images, the user has to download the firmware image from the manufacturer and patch it by themselves.
For this, a Linux based operating system is required, since we need to mount the *ext4 file System image* of the firmware.

Sadly, neither OSX nor WSL (the Windows Subsystem for Linux) contain ext4 drivers so you definitely need some kind of Linux installation. A VM should be sufficient, though.

### Dependencies
There are a few dependencies required for building the image. Please refer to your Linux distributions documentation to find out how to install them.
* bash
* openssh (for ssh-keygen)
* ccrypt
* sed
* dos2unix

### Root Access
If you plan on being able to connect to the robot via SSH, you will need a public/private ssh keypair. **This is not required to run valetudo.**
It's useful to fetch logs and assist the development if you encounter any bugs, though.

If you do not have a keypair yet, you can generate one with the following command
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
Per default, the generated keys will be created in `~/.ssh`. 
If you choose to create the keys in another location, remember your chosen location for later.

## Image Building
ImageBuilder isn't updated yet and neither is valetudo so I can't say much here.

This WIP



