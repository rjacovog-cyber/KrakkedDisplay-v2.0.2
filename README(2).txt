KRAKKED DISPLAY - README
========================================================================

Krakked Display plays GIFs and pictures on the screen of an NZXT Kraken
cooler without NZXT CAM. It can also show CPU, GPU and liquid
temperatures on top.

This is an unofficial program. It is not made or supported by NZXT.


READ THIS FIRST
========================================================================

1. QUIT NZXT CAM BEFORE YOU USE THIS PROGRAM.
   Both programs control the same screen, and they will fight over it.
   Closing the CAM window is not enough: right-click the CAM icon in the
   tray (next to the clock) and quit it there.
   If CAM starts with Windows, turn that off too, or it will be back
   after the next restart.

2. CHECK YOUR COOLING WHILE CAM IS CLOSED.
   Krakked Display never changes pump or fan speeds. With CAM closed,
   nothing adjusts them for you either. The cooler is expected to stay on
   the last settings it was given.
   The first time, run a game or another heavy load and watch the liquid
   temperature and pump speed in the Krakked Display window.
   If the pump speed shows 0, or temperatures keep climbing, stop the
   load, quit Krakked Display and open CAM again.

3. THIS IS NEW SOFTWARE.
   It was tested against a simulated cooler, not a real one. Keep NZXT
   CAM installed so that you can always go back to it.

4. NEVER RUN A CAM FIRMWARE UPDATE WHILE KRAKKED DISPLAY IS OPEN.
   Quit Krakked Display from its tray icon first.


WHAT YOU NEED
========================================================================

- 64-bit Windows 10 or 11
- One of these coolers:
    Kraken 2023 (240 x 240 screen)          firmware 2 or newer
    Kraken Elite 2023 (640 x 640 screen)    firmware 2 or newer
    Kraken Plus 2024
    Kraken Elite 2024
- If your firmware is too old, the program says so. Update it once in
  NZXT CAM, quit CAM, then open Krakked Display again.


INSTALLING
========================================================================

1. Quit NZXT CAM from its tray icon.
2. Run KrakkedDisplay-Setup.exe.
3. Windows may show a blue "Windows protected your PC" box, because the
   installer is not signed. If you trust where you got the file, choose
   "More info", then "Run anyway".
4. Pick the shortcuts you want and finish.

The Start menu gets a "Krakked Display" folder with the program, this
readme and the uninstaller.


PLAYING A GIF
========================================================================

1. Open Krakked Display.
2. Check that your cooler's name and firmware appear under the
   "Start with Windows" box.
3. Press "Add GIF..." and choose one or more files.
   GIF, WebP, PNG and JPG all work.
4. It starts playing. To play another one, double-click it in the list.
   You can also right-click it to play or remove it.

Stop          goes back to the cooler's own temperature screen
Fill screen   crops the GIF to fill the round screen
Show whole GIF
              fits the entire GIF, with black bars if needed
Brightness    sets the screen's brightness
Rotation      turns the picture if your cooler is mounted sideways

Speed: there is no limit in the program. A GIF plays as fast as it was
made, up to what the cooler can take. The fps number in the window shows
what the cooler really gets. For 60 fps, use an animated WebP or a GIF
that was made at that speed. A slow GIF does not get smoother.

THE PROGRAM HAS TO KEEP RUNNING. The PC sends every frame to the cooler,
so the GIF stops when the program quits.

Closing the window does not quit it. It keeps playing from the tray.
To quit: right-click the tray icon (a coral tentacle in a dark circle)
and choose "Quit".

To have it start by itself, tick "Start with Windows".


SAVED GIFS
========================================================================

Every file you add is copied to this folder:

    %LOCALAPPDATA%\KrakkedDisplay\GIFs

- "Open folder" takes you there. Files you drop in also show up in the
  list.
- "Remove" deletes the saved copy. The original file you added it from
  is not touched.
- If you dropped a file straight into the folder, that file is the only
  copy the program knows, and "Remove" deletes it for good.


CHANGING GIFS AUTOMATICALLY
========================================================================

Tick "Change GIF every" under the list and set a time in seconds or
minutes. The shortest is 5 seconds. "Shuffle" picks at random.
Cycling only runs while something is playing.


GIPHY
========================================================================

A GIPHY API key is already included, so there is nothing to set up.
Press "Browse GIPHY...".

Then search or press "Trending". Click a GIF to see it move.
Double-click it to add and play it.

Good to know:
- GIPHY GIFs need an internet connection each time they play. GIPHY does
  not allow programs to save copies, so they are not in your GIFs folder.
- The key allows a limited number of searches per hour (100 for a new
  key). Everyone who uses this installer shares that limit.
- To use another key, press "API key" in the GIPHY window. You can make
  a free one at https://developers.giphy.com/dashboard/ (choose API, not
  SDK).
- The program never shows the saved key.
- DO NOT POST THE INSTALLER PUBLICLY. The key is hidden from view, but a
  determined person could still dig it out of the files.


TEMPERATURES
========================================================================

Open the "Temperatures" tab and tick "Show temperatures over the GIF".
You can choose which ones to show, and set the size, opacity, position,
text color and Celsius or Fahrenheit.

"Font" lists the fonts installed on your PC. Click the list and type a
letter to jump to it. Symbol fonts such as Wingdings show pictures
instead of numbers.

To place them yourself, drag each temperature on the round preview. They
snap to the middle and stay inside the screen. Top, Middle or Bottom
lines them up in a row again.

To resize one, put the mouse on it in the preview and use the scroll
wheel or the up and down arrow keys. With the mouse on an empty part,
all of them change. The Size slider gives them all the same size.

To show only temperatures, tick "No GIF, only a color" in the Saved GIFs
tab. "Color..." next to it sets the color behind them. While it is
ticked, cycling and temperature levels are paused. Untick it, or
double-click a GIF, to go back.

Liquid               comes from the cooler. Nothing extra needed.
NVIDIA GPU           comes from the NVIDIA driver. Nothing extra needed.
CPU, AMD/Intel GPU   need a one-time setup, because Windows only allows
                     this with administrator rights and a driver.

To set up the CPU temperature:

1. In the "Temperatures" tab, press "Set up CPU temperature...".
2. Read what it installs and press OK, then allow it when Windows asks.
3. The temperature should appear within a few seconds. If it does not,
   restart the PC.

It installs two things:
- Krakked Display Sensors: a small background program that starts with
  Windows and only reads temperatures. It does not use the network.
- PawnIO: the driver it needs. It is made by namazso and is also used
  by LibreHardwareMonitor and other monitoring programs.

The CPU number is the "CPU Package" temperature on Intel processors and
the equivalent "Tctl/Tdie" temperature on AMD Ryzen.

Some games with strict anti-cheat software object to hardware monitoring
drivers. If a game complains, uninstall PawnIO in Windows Settings > Apps.

If you already use LibreHardwareMonitor with its web server turned on,
Krakked Display can read from that instead.

A reading of "--" means that temperature is not available right now.

The overlay is for information only. It does not warn you or protect
your PC if something overheats.


CHANGING THE GIF BY TEMPERATURE
========================================================================

The "Temperature levels" tab can switch to another GIF when your PC gets
warm. You can set up to three levels.

1. Tick "Change the GIF by temperature".
2. Choose what to go by: CPU, GPU or liquid. The tab shows the current
   temperature, which helps to pick sensible numbers. Liquid stays much
   cooler than a CPU, so it needs lower ones.
3. For each level, set the temperature it starts at and choose one of
   your saved GIFs. Leave a level on "(not used)" to skip it.
4. Press Play if nothing is playing yet.

- The hottest level that is reached plays.
- Below the lowest level, your normal GIF plays, or the cycling goes on.
  Cycling pauses while a level is playing.
- A level starts after about 4 seconds, so short spikes are ignored. It
  ends when it is 3 degrees Celsius cooler than its temperature.
- If you play another GIF while a level is active, it comes on when the
  temperature has dropped.
- CPU needs the one-time setup described above.
- This is decoration, not protection. Your PC does not get cooler, and
  you should not rely on it to notice overheating.


SCRIPTS
========================================================================

The "Scripts" tab runs small Lua programs that control the display, such
as a clock, night dimming or your own ideas. Choose one of the examples
and press "Run". "Edit" opens a script in Notepad. Press "Restart" after
you save a change.

"Guide" explains how to write your own. It is also in the Start menu as
"Scripting guide".

Scripts cannot reach your files, other programs or the internet, and
cannot change pump or fan speeds. A script can still do annoying things
on the display, such as flashing. "Stop script" ends it.


IF SOMETHING GOES WRONG
========================================================================

The message under "Start with Windows" tells you what is happening.
The version number is in the title bar of the window.
In Task Manager the program is called "Krakked Display".

"Another program is using the cooler's screen"
"The cooler is not answering"
    NZXT CAM is probably still running. Quit it from its tray icon. If
    it is not in the tray, look for "NZXT CAM" in Task Manager.

"No supported Kraken with a screen was found"
    Check that your model is in the list above. If it is, restart the
    PC. If that does not help, shut down and check the cooler's USB
    cable inside the case.

"The cooler has firmware ..."
    Update the firmware once in NZXT CAM, then quit CAM.

The screen flickers or keeps switching pictures
    Another program is controlling the screen too, usually NZXT CAM.

The GIF looks choppy
    The program skips frames if the cooler cannot keep up. Try a GIF
    with fewer frames per second.

The GIF stops after sleep
    Wait a few seconds. The program reconnects by itself.

"GIPHY did not accept the API key"
    Press "API key" in the GIPHY window and paste it again.

Nothing helps
    Quit Krakked Display from its tray icon and open NZXT CAM.


GOING BACK TO NZXT CAM
========================================================================

1. Untick "Start with Windows" in Krakked Display if you had it on.
2. Right-click the Krakked Display tray icon and choose "Quit".
3. Open NZXT CAM and set up the screen there.


UNINSTALLING
========================================================================

1. Quit Krakked Display from its tray icon.
2. In the Start menu, open the "Krakked Display" folder and choose
   "Uninstall Krakked Display". You can also uninstall it from
   Windows Settings > Apps.

If you set up the CPU temperature, it also offers to remove Krakked
Display Sensors. The PawnIO driver stays, because other programs may use
it. You can uninstall it in Windows Settings > Apps.

This also deletes your settings and GIPHY key. Your saved GIFs and
scripts are left in place. To remove them too, delete this folder:

    %LOCALAPPDATA%\KrakkedDisplay

Tip: you can paste any path that starts with % into the File Explorer
address bar.
