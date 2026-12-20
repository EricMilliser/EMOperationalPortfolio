# Secure Wipe Writeup

## Situation:
I had been given the task of securely wiping multiple devices with variants that all had sensitive data in them. The devices varied in OS and processes required to wipe the computers.

## Tasks (In order):
1. Confirm data is to be wiped (documentation confirming I needed to erase these devices)
2. Gather details about devices (storage devices and OS)
3. Establish plan for each devices
4. Perform plans
5. Confirm each device individually is wiped
6. Document
7. Repeat for all devices

## Actions:
- For Chromebooks, I used the power wash functionality that came with the computer, then verified a fresh install following.
- For Windows/Linux Computers with hard-drives, I booted into the UEFI/BIOS bootloader and used a usb with a DBAN image loaded into it, started up the wipe process, and verified full wipe following.
- For any device running Windows/Linux with solid-state drives, I had to perform UEFI/BIOS secure erase specific to SSDs. Some of the motherboards did not have this functionality, and I would have to search the manufacturer of the SSD to find their software tools to perform the wipe.

## Results:
Devices were wiped and ready for fresh install/usage. Confirmation of devices wiped and documentation began, as well as integrating and/or moving devices out of inventory as needed.

## Reflection:
It is critical to be able to keep all data you find wiped entirely. Every device you get, preowned, thrifted, swapped, or otherwise, confirming no latent data that is sensitive can be found is a critical step. Factory resetting is a regular task that is found in many IT workflows, especially with low-level malware finds itself on one of your endpoints.
