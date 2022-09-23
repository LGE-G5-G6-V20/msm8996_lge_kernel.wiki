# Issues

* ~Audio over HDMI doesn't work: Audio gets routed to the phone's speakers instead. Happens on V20 and G5~ - Fixed, see the `Fixes` section below.

* Camera doesn't work: It's close, but still fails when trying to actually use it. Seems to be something on ISP.

* Infrared Blaster: It's in the "almost works" territory ever since 3.18 got updated. Currently we have some minor improvements to it in the form of suspend/resume routines that not only improve power consumption, but also help it work a bit better at sending signals.

# Fixes

### Audio over HDMI: 

> Turns out this one was a regression from changing the mtp audio props in the device trees. By not including the following commits in the newer source:
>
> [Delete "sound-9335" node from msm8996-mtp.dtsi](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/e530bfc4e3d1aa8ffedf3beb72b82524a87ab9a7)
>
> [Change how we handle msm8996-mtp additions](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/6e0cfaf362cf99972862fa9b3a3278dd44ba1ab3)
>
> And adding some adjustments to G5 and G6 such as: [This one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/e0199ae78d6d8eac7ee2104fb75d3968e308d26d) and also [this one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/34b4213ab100ee77e8079014601faddc118cadfb) seems to have fixed audio as a whole for all phones.

### Camera:

> Not completely fixed yet, but we already have some fixes in place:
>
> [Disable MSM's legacy camera](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/c198d5e198132c00d9bee3e7d7f5c13bd5d0719e)
>
> [fix for older blobs](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/e8d9bf5e2e107aca42ea3af609af8a0559ace0c8)
>
> [Adjust the LGE ifdefs in msmb_camera.h](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2a76a9721426a87355551e54eda9804fc419066e)
>
> [Make LGE additions be easier to toggle.](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/51bf290f6bfeda89a075afe91fe0fde792bc37bf)
>
> Those aren't enough to get camera fully working yet, so there's more to come.

### Infrared

> As of yet, we only have a single commit that helps it work better: 
> 
> [Fiddle with the IrRC driver ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1531d257ec338b2319877a34a316b8dbebd7d295)
>
> We'll need some additional adjustments to IR if we are to fix it kernel-side without depending on the rom's consumerIR hal patches.