[Here](https://github.com/adenine/Interactive-Installation-Bootstrap/wiki) is an immensely helpful wiki for bootstrapping OSX computers. It is mostly targeted to OSX 10.7.5.

###Deployment post-mortems
* [deployment-via-git](https://github.com/quinkennedy/deployment-via-git/tree/66877354e6587f6b3b23d3805abdd5034656167b)
    - Scripts used for deployment/management via `ssh` and `git`
    - This seems like a helpful model for a situation where lots of development occurs on the target machines and needs to be tracked back into the main repository.
* [deployment-to-windows](https://github.com/labatrockwell/deployment-to-windows/tree/f15257d75d7ba361628cda1b680edec71c6d1e97/test%20config%20scripts)
    - Scripts used for deployment/management via `ssh` and `rsync` using `Cygwin` on the target machines (Windows 8 & 8.1 laptops)
    - This worked very well by-and-large, especially for an event-type installation.
    - The usage of Bash, Batch, and Powershell scripting made it fairly easy to find techniques for changing configurations.
    - The time spent scripting setup was much appreciated by collaborators since they could follow a few simple steps to be able to deploy and test code themselves on the target devices.