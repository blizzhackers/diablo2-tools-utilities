# How to run multiple Battle.net game instances on same PC: D2R, SCII, HotS

1. First you need a PC that can handle multiple games at once.

2. You need as many blizzard accounts as many instances you want to run at the same time.
	Licenses of non-free games should be bought for each account involved. Open each Bnet account, on top left click Settings.
	Select “App” and scroll to bottom and check the box “Allow Multiple instances of Battle.net”.
	Also a bit up, for On Game Launch choose “Exit Battle.net completely”, from drop down list.
	Do this on each new account you made by logging out and logging into the other.
	It is not against the TOS to run multiple windows of same game, in the same time, one after another, as long as you DO NOT USE any kind of automation on them.

3. Make copies of your game folders as many times as you want running, like:
	- .../Diablo II Resurrected
	- .../Diablo II Resurrected_2
	- .../Diablo II Resurrected_3
	- .../StarCraft II
	- .../StarCraft II_2
	- .../Heroes of the Storms
	- .../Heroes of the Storms_2

4. On your desktop make shortcuts of your game launchers, finding them in main folders of the game:
	- d2r1 with target “…\Diablo II Resurrected\Diablo II Resurrected Launcher.exe”
	- d2r2 with target “…\Diablo II Resurrected_2\Diablo II Resurrected Launcher.exe”
	- d2r3 with target “…\Diablo II Resurrected_3\Diablo II Resurrected Launcher.exe”
	- sc2-1 with target “…\StarCraft II\StarCraft II.exe”
	- sc2-2 with target “…\StarCraft II_2\StarCraft II.exe”
	- hots1 with target “…\Heroes of the Storm\Heroes of the Storm.exe”
	- hots2 with target “…\Heroes of the Storm_2\Heroes of the Storm.exe”

5. Go to download the free “Process Explorer” app, from Microsoft https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer.R-click “procexp64.exe”, select Properties - Compatibility and check the box “Run this program as an administrator”
	Make a shortcut of procexp64.exe on your desktop, or pin it to the taskbar.

6. Start the first instance of the game using the shortcuts you made at step 4
	First appears the battle.net app log in window.
	Press “Switch account”, then complete  “Email” box - “Continue” - “Password” box.
	Don’t check the box “Keep me logged in”. Then press “Log in”.
	On first battle.net account app, press “Play” on desired game, according to the shorcut you pressed.
	Wait the game to log in. You can also enter ‘Lobby’ with desired char.

7. Using Process Explorer from step.5, go to the desired *.exe (D2R.exe, SC2_x64.exe, or HeroesOfTheStorm_x64.exe) process and force close the Handles.
   View → Show Lower Pane (Ctrl+L), first tab, find them in the list, Right click → Close Handle

![PE image](https://github.com/blizzhackers/diablo2-tools-utilities/blob/master/d2r%20pe.jpg)

>*Right click → Close Handle*

    *Diablo II Resurrected*
    Event
        \Sessions\1\BaseNamedObjects\DiabloII Check For Other Instances
    
    *StarCraft II*
    Event
        \Sessions\1\BaseNamedObjects\StarCraft II Game Application
    Section
        \Sessions\1\BaseNamedObjects\StarCraft II IPC Mem

    *Heroes of the Storm*

     Event
        \Sessions\1\BaseNamedObjects\Heroes of the Storm Game Application

     Section
        \Sessions\1\BaseNamedObjects\Heroes of the Storm IPC Mem

8. Press the Windows key, and from your desktop start the second instance of game using the shortcuts you made at step 4, and continue like step 6.

9. Repeat step 7. for second instance of game

10. You can personalize each bnet account, about window’s position and favorite games.
    Other settings, like download, or others won’t be kept.
	For multiple D2R windows settings of previous window and those of the last closing window will be kept, no matter of the account used.
