### NOTE: As of v0.7, Freelancer: HD Edition should work out of the box on Windows XP, provided a [simple installation](https://github.com/FLHDE/freelancer-hd-edition/wiki/Freelancer:-HD-Edition-installation-instructions#simple-installation-not-recommended) has been performed. However, please note that choosing to play the mod on Windows XP will not benefit you in any way. Freelancer: HD Edition was made specifically to run as good as possible on modern operating systems. The mod includes fixes for all known compatibility issues that would normally occur on newer systems. Moreover, the mod comes with several graphics-related enhancements that do not work on Windows XP. The gameplay experience will be worse without them.

It is not recommended to run Freelancer: HD Edition on Windows XP since the mod specifically focusses on supporting modern operating systems and running smoothly on there. If you tried to run the mod on Windows XP regardless, you may have seen the following error message:

![image](https://github.com/BC46/freelancer-hd-edition/assets/45081813/d2f42ddc-7cc5-481f-bdee-78dd9541194a)

To fix this, in the EXE folder of Freelancer: HD Edition installation directory, delete the `dinput8.dll` file. Freelancer: HD Edition should now run, but you may still encounter the following error message when launching the game:

![image](https://github.com/BC46/freelancer-hd-edition/assets/45081813/572f7da6-f7b8-4393-9893-55f1027600d0)

Despite this message, the game still runs without issues. Though you can get rid of the error message by deleting the `flplusplus.dll` file in the EXE folder of your Freelancer: HD Edition installation directory. flplusplus is a nice plugin that adds some additional features to the game, but it is targeted towards later versions of MSVC, which are unfortunately not supported on Windows XP.