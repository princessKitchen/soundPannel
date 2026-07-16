# Sound control pannel for Arduino Pro Micro

This code is made to convert a Arduino Pro Micro into a sound control pannel for your pc. 
/!\ I didn't write all this code it's a modification of ![deej](https://github.com/omriharel/deej) code

## Hardware

You'll need an Arduino Pro Micro, 4 variables resistances (sliders) and 8 10k Ohms resistances
You can easly edit the arduino and the deej code to add more sliders

## Schematic

You need to add a resistance to the GND and the 5V of each slider and plug the third pin of your slider to a Ax pin

## Software

The code on the arduino is writen in C for the pc side you need to download the repo of the ![deej app](https://github.com/omriharel/deej)

## Config

After downloading the programs and uploading the arduino code you'll need to open the `config.yaml` file and choose the right COM port.
In the list on apps on top you can choose the exe file you want to control with each slider.

```yaml
slider_mapping:
  0: master
  1: chrome.exe
  2: spotify.exe
  3:
    - helldivers2.exe
    - rocketleague.exe
  4: discord.exe

# set this to true if you want the controls inverted (i.e. top is 0%, bottom is 100%)
invert_sliders: false

# settings for connecting to the arduino board
com_port: COM4
baud_rate: 9600

# adjust the amount of signal noise reduction depending on your hardware quality
# supported values are "low" (excellent hardware), "default" (regular hardware) or "high" (bad, noisy hardware)
noise_reduction: default
```

- `master` is a special option to control the master volume of the system _(uses the default playback device)_
- `mic` is a special option to control your microphone's input level _(uses the default recording device)_
- `deej.unmapped` is a special option to control all apps that aren't bound to any slider ("everything else")
- On Windows, `deej.current` is a special option to control whichever app is currently in focus
- On Windows, you can specify a device's full name, i.e. `Speakers (Realtek High Definition Audio)`, to bind that device's level to a slider. This doesn't conflict with the default `master` and `mic` options, and works for both input and output devices.
  - Be sure to use the full device name, as seen in the menu that comes up when left-clicking the speaker icon in the tray menu
- `system` is a special option on Windows to control the "System sounds" volume in the Windows mixer
- All names are case-**in**sensitive, meaning both `chrome.exe` and `CHROME.exe` will work
- You can create groups of process names (using a list) to either:
    - control more than one app with a single slider
    - choose whichever process in the group that's currently running (i.e. to have one slider control any game you're playing)

## Requirement

#Windows
Just windows

#Linux
Install `libgtk-3-dev`, `libappindicator3-dev` and `libwebkit2gtk-4.0-dev` for system tray support. Pre-built Linux binaries aren't currently released.
