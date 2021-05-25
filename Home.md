![](https://github.com/TonyWhitley/rF2headlights/blob/master/Documentation/Configurer.JPG)

Prompted by [this thread](https://forum.studio-397.com/index.php?threads/flashing-lights.63774/) here is a program that adds various controls of the headlights in rFactor 2.

* Flashing to warn a slower car
* Flashing in the pits
* Turning on the headlights automatically

# Installation

Go to [the release page](https://github.com/TonyWhitley/rF2headlights/releases) and download the latest .exe file to a folder on your computer.

Run rF2headlights.exe and set it up the way you want.

## Shared Memory
To control the headlights rF2headlights depends on [rF2 Shared Memory Tools](https://forum.studio-397.com/index.php?threads/rf2-shared-memory-tools-for-developers.54282/) by [The Iron Wolf](https://forum.studio-397.com/index.php?members/44836/) which must be installed in rFactor. If you have already installed [Crew Chief](http://thecrewchief.org/forum.php) (and if you haven't, you're missing out!) that will have installed the Shared Memory already.  If not, follow the instructions in [rF2 Shared Memory Tools](https://forum.studio-397.com/index.php?threads/rf2-shared-memory-tools-for-developers.54282/)

## Setting up rF2headlights

**When you change one of these and press **Save configuration** you have to _close the program down_ and restart it before the changes will take effect.**

On the left are the buttons or keys that you use

_You don't have to use all of the controls_

**Toggle headlights** is the same as the present control

**Flash headlights** will flash them **Overtake flash count** times

**Headlights on** and **off** switch the headlights no matter whether they are on or off (like the switch in a real car)

***

**Below that is the key that is sent to rFactor to control the headlights, the Ctrl key in this case.**
rFactor must be set up to use that key to toggle the headlights.

***

In the middle are the Headlight Options

**Flash when pit limiter on** will flash them when the pit limiter is on (wherever you are)

**Flash when in pit lane** will flash them automatically when you enter the pit lane and stop them when you leave

**Headlights on at start** will turn the headlights on when you get in the car, you can turn them off if you want

**Overtake flash count** is the number of times the lights are flashed.

You can set the durations (in milliseconds) of the flashes with the sliders.

**Automatic headlights** will turn the headlights on for you when other drivers do. The slider selects when they turn on:
* Driver turns them on (i.e. not automatic)
* At least one other driver has them on
* More than one other driver has them on
* At least half of the other drivers have them on
* All the other drivers have them on

***

On the right is a Status window which shows what rFactor is up to.

# Using rF2headlights once you've set it up
Just run rF2headlights.exe

It will handle the buttons you press and control the headlights by sending the keypress (**H** is the default)

