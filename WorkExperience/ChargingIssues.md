# Charging Issues Troubleshooting Write-up

## Situation:
An end-user complained about following an update, their laptop had stopped charging entirely. It would progress to slowly drain battery until death, only to shut down and recharge after death.

## Tasks:
1. Determine why computer was not charging
2. Implement a solution
3. Provide documentation

## Actions taken:
Since it would charge after death, I had previously run into a similar problem with my own computer after changing the in-windows system battery performance options after a battery swap. I talked to the user asking if they or anyone had recently changed the battery issues. The user had said they had changed things in the windows and BIOS settings trying to find why it wasn't charging through tutorials. I checked in the windows power settings and reset to the recommended defaults. I then went to the BIOS settings and changed the charging settings to a balanced (recommended) setting. After booting back into Windows, I confirmed the device was charging. I gave the user a very brief explaination that settings can get crossed up in updates, usually microsoft can fix them but not always. In this case though, I did say that if they have any issues like this in the future, to check if the devices are on their recommended defaults.

## Results:
User's charging issues seized and they were able to return with no futher report.

## Reflection:
While my own device was mainly due to a recent battery change, even OS updates can change the defaults from time to time. Check there first or check for error reports/fixes. 

## Application to Cyber:
This is extremely applicable because these types of errors are the exact ones you can even see in cyber incidents. New updates with new features or changes to previous software can add new vectors and vulnerabilities. With something as widespread and used as Windows, this is especially true. While most cyberattacks stem from forgotten/overlooked misconfiguration or not updating dependencies/requirements with the best standards, that same can apply to any software that didn't audit or quality test for security.


