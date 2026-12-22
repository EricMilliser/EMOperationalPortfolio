#  Corrupted OS Troubleshooting writeup

## Situation:
On the worksite, it was common for old computers to be moved around spaces as needed. Since no onsite IT service team exists, frequently end-users move and perform fixes themselves. One such computer had been recently moved from the oldest building on site to a newer work area that had only recently become used. The computer when booting, would pull the splash screen fine, only to pull a Bluescreen of Death (BoD), and a recovery mode appearing that a "boot device was not found."

## Tasks:
Determine root cause, develop a solution, implement and verify. Provide documentation for the site's team for future similar problems.

## Actions Taken:
1. Gathering information: Navigating through the recovery menu, it was found that the computer was functioning mostly fine other than a BoD with varying errors and no boot device. I asked the user that moved it if any fixes had been done recently on the device. The user had said that the device's drive had been recently replaced with a drive from a another computer, and had to have a screen replaced as well due to the computer being found with other broken devices. 
2. Checking based on that information: Navigating through the BIOS menu, I determined that the drive used was a hard disk. After seeing this, I asked the user whether the drive had worked previously, and confirmed that the user didn't know entirely since the other device had not booted.
3. Developing Solution: I wrote up a request for the team to acquire a drive compatable with the computer's motherboard after gathering the information, and implemented the drive. After the drive was installed, a fresh OS and a call to the site's third-party microsoft support, a new windows was installed and syncronized as needed.
4. Verifying full fix: Having multiple users login and verify that they can access needed resources with no error over the typical period confirmed this.
5. Writing up a documentation: Given the OS potentially was corrupted with a failing Hard Drive or missing requirements, I just wrote and gathered information about storage devices and provided options for regular swapping and/or backups of data required on devices. 

## Results:
Full functionality returned and no further errors had been reported.

## Reflection:
Corrupted OS and bootloaders can always be a tricky problem, especially when it comes around a major software update. Discerning between information was a critical skill in this, and is very applicable in any troubleshooting/problem solving method.
