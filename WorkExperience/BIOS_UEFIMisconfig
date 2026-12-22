# BIOS/UEFI Misconfiguration Troubleshooting Writeup

## Situation:
Upon a recent configuration change, an end-user complained about erratic battery/performance issues. Sometimes the computer would intermittently shut down during tasks with no error, sometimes the battery would charge slower, faster or not at all. Furthermore the user was regularly working on the device with multiple OS installations for development tasks.

## Tasks:
1. Determine all that had changed
2. Check for Overclocking settings/performance tuning
3. Remedy/assist the User with their end-goal with the device, providing assistance on where the device might be misconfigured
4. Verify functionality
5. Document

## Actions Taken:
When the user described the issues to me, I checked for any recent updates and some of the factory default settings for the device. I asked them all the information they had changed recently as I was gathering the required device details. They had said they were tuning the device with OS specific configurations for performace between Windows and a Linux installation. I asked them to show me what they had changed and were the files/configs were.
After being shown multiple files, and inspecting the elements, then being shown the BIOS configuration, I noticed that some of the settings had not lined up. The device was a gaming laptop that came with overclocked settings tuned by the developers prior. The user had added configurations to work with battery usage during performance heavy games/tasks. 

I assisted the user with implementing the BIOS/UEFI settings to match across all OS settings, including pulling up the proprietary Windows app the computer came with and managed to get the configuration to be turned on via a hotkey shortcut across the OS's. If the user wished to get on a performance heavy task or off, they would press the hotkey combination to turn the mode on/off. Implementhing this on windows was simple, on the Linux system, it required going into the files within the /etc/, /sys/ and /usr directory that had been altered in the process and changing multiple files with settings that they had created.


## Results:
User confirmed that the solution implented had allievated their problems and hasn't reported any errors since. Documentation was provided in the process to assist the user with any futher changes they want to make and a list of the files that need to match.

## Reflection:
Configuring a device for a users needs can be tricky at times. Sometimes a user wants to do something very specific, but might or might not have the full knowledge and or be overthinking the issues that might arise. In issues like these, offering support through guidance is best in these situations. I find cases like this fun because it invokes that same curiousity I find in many of my peers, especially ones who enjoyed video games. Similar problems that come up in the future I'll make sure to be able to provide attention through guidance and finding resources required, as end-user's needs can vary drastically.
