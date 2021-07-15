## Raspberry Pi Camera

* [Use raspi-config to enable camera](https://www.raspberrypi.org/documentation/configuration/camera.md)
* [Update udev rules](https://www.losant.com/blog/how-to-access-the-raspberry-pi-camera-in-docker) (I did this for both vchiq and vcsm, not sure if both necessary)
* [Revert 2 commits](https://www.raspberrypi.org/forums/viewtopic.php?t=275372&start=250#p1714821)
* Rebuild userland for 64bit
* `ln -s vcsm /dev/vcsm-cma` -- highly unclear why this is needed

Pro-tip: when building a Docker image that includes `picamera`, set this env:
```dockerfile
ENV READTHEDOCS=True
```
It informs picamera not to scream that it can't find a camera when building (presumably b/c it must be built as part of RTD generation). It builds fine; why it needs the hardware during build time I have no idea.