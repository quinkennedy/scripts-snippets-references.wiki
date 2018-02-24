# Getting HMD info
```
bool hasXR = XRDevice.isPresent;
bool usingXR = XRSettings.isDeviceActive;
// you can use XRSettings.enabled to enable/disable using the headset
string typeofXR = XRSettings.loadedDeviceName;
string whichXR = XRDevice.model;
```

`XRSettings.loadedDeviceName` and `XRDevice.model` can be:
* WindowsMR
* OpenVR
  - Vive MV
* cardboard
* daydream

re: cardboard/daydream:
> VRSettings.loadedDeviceName returns whether the application is running in daydream mode or cardboard mode. This has nothing to do with the headset that is paired. 