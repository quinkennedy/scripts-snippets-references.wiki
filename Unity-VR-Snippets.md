# Getting HMD info
```
bool hasXR = XRDevice.isPresent;
bool usingXR = XRSettings.isDeviceActive;
// you can use XRSettings.enabled to enable/disable using the headset
string typeofXR = XRSettings.loadedDeviceName;
string whichXR = XRDevice.model;
```
`XRSettings.loadedDeviceName` can be:
* WindowsMR
* cardboard
* daydream

`XRDevice.model` can be:

re: cardboard/daydream:
> VRSettings.loadedDeviceName returns whether the application is running in daydream mode or cardboard mode. This has nothing to do with the headset that is paired. 