# About this repository

The main branch is currently **cm-12.1-tomato**.

Most of the files are based on the CM-12.1 sources for the Yu Tomato because the hardware of that phone seems to be the closest match to the hardware of the HTC One M8s.

Right now it's one big unsorted mess. I plan to change all that, and the more help I can get, the quicker it will happen. Right now I don't know if it will even get anywhere at all, but I have some hope now that a very experienced Cyanogenmod/HTC developer has agreed to help me along.

#### Quick rundown

* The HTC One M8s is an `msm8939` (board) and `msm8916` (kernel) hybrid.

* `BoardConfig.mk` as modified by me (voidzero) contains device-specific settings, for example, the size of the boot, system, and user partitions. Those things are all initialised *after* inheriting the generic `cyanogen/msm8939-common` device tree, for phones that are similar to this one. It's a work in progress.

* Right now, the vendor extraction scripts are not yet finished! To learn more, see [this commit](https://github.com/M8s-dev/android_device_htc_m8qlul/commit/5c3b62b894d70a93fc497af056c7e032574d4b61).

* A lot of files are crudely edited.
I don't know much about android development and compilation yet. Although I have studied a lot, I'm no where close to where I want to be. I know a lot about Linux, but, unfortunately not about Android. Here be dragons, lots of 'em.