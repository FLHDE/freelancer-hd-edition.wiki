## Possible solution #1
In Freelancer: HD Edition version 0.5, some players reported having issues with the flplusplus plugin.

1. Inside the `EXE` folder of your HD Edition installation directory, open the `dacom.ini` file. 
2. Inside this file, below `[Libraries]` on line 33, you should have `flplusplus.dll`.
3. Simply put a semicolon in front of this line; so it should now look like `;flplusplus.dll`.
4. Save the file and exit.

If this solution didn't work for you, you may revert the change you made in `dacom.ini`.

## Possible solution #2

This issue may be caused by save files that still remain from a Freelancer playthrough with a different mod.

In your file explorer, go to Documents/My Games/Freelancer/Accts.
Rename the SinglePlayer folder to anything you want, e.g. "SinglePlayer_bak".

It's also good to know that there's an option in the installer that will ensure save files are saved in a different folder. Enabling this may help resolve conflicts when having multiple mods installed simultaneously. 

## Possible solution #3
If you're on Windows 10 or 11, you need to have DirectPlay enabled in order to play Freelancer.

Go to Control Panel -> Programs -> Turn Windows features on or off, and ensure "DirectPlay" under "Legacy Components" is checked.

## Possible solution #4
Please ensure you installed Freelancer: HD Edition with a clean Freelancer installation. If unsure, uninstall Freelancer and make sure all the installation files have been deleted. Next reinstall Freelancer.

## Possible solution #5
Try reinstalling the mod, but on the `Graphics API` page, make sure `dgVoodoo` is not checked. It can cause issues on some PC's.

## Possible solution #6
If none of these worked, please contact us on our Discord server; we'll help you out.

[![Support Server](https://img.shields.io/discord/873144025350295612.svg?label=Freelancer:%20HD%20Edition%20Discord&logo=Discord&colorB=7289da&style=for-the-badge)](https://discord.gg/ScqgYuFqmU)

