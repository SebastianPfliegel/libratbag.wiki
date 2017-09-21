libratbag provides a daemon to configure gaming mice with hardware profiles. It consists of a couple of components but the only real user-visible component is ratbagd, a DBus daemon that provides the API applications can use to configure the mice.

# FAQ
## Is my device supported?
For a quick check which devices are currently supported, see the device files in this directory: https://github.com/libratbag/libratbag/tree/master/data/devices

## My device isn't supported yet, will it be?
Depends, largely on **your** efforts because it may require reverse-engineering the driver. Start at [[Developers]] and go down the rabbit hole from there.

## Building and installing libratbag
See the [README.md](https://github.com/libratbag/libratbag/blob/master/README.md) that comes with libratbag

## Piper does (not) ....
[Piper](https://github.com/libratbag/piper) is the GTK-based GUI that connects to libratbag. Anything that has to do with the GUI itself should be filed as [piper issues](https://github.com/libratbag/piper/issues/). A device that does not show up or does not configure correctly, is likely a libratbag issue.