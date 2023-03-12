# Issues

* ~Audio over HDMI doesn't work: Audio gets routed to the phone's speakers instead. Happens on V20 and G5~ - Fixed, see the `Fixes` section below.

* ~~Camera doesn't work: It's close, but still fails when trying to actually use it. Seems to be something on ISP.~~ - Fixed, for the V20 and G6 at least. Details in the `Fixes` section below.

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

### Audio over headphone jack on G5.

> That one was a rather simple fix, we only had to remove some sink widgets by cherry-picking [this](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/f80233664e2cbeb45a96175155a4d10cad8b4b28).

### Camera:

> Not sure if it works for all phones yet, but it's confirmed to work on V20 & G6 now and we already have some fixes in place:
>
> [Disable MSM's legacy camera](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/c198d5e198132c00d9bee3e7d7f5c13bd5d0719e)
>
> [fix for older blobs](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/e8d9bf5e2e107aca42ea3af609af8a0559ace0c8)
>
> [Adjust the LGE ifdefs in msmb_camera.h](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2a76a9721426a87355551e54eda9804fc419066e)
>
> [Make LGE additions be easier to toggle](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/51bf290f6bfeda89a075afe91fe0fde792bc37bf)
>
> [msm: camera: sensor: Fix video node creation](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/0b503883f2d7b827106af37e41ac2eb97b53715f)
>
> [~~Revert "msm: camera: sensor: Add OIS read functionality"~~](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/0eb976a86fbe546bf88a550f65704aa11bfe9118) - Removed, doesn't help.
>
> [msm: camera: isp: Fix memory leaks in vfe probe](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/3f6e998db7a8ba29045fb4f0a7fb2a21b2b72608)
>
> [camera: isp: Add an LGE ifdef for vfe_fuse attribution](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1b7c61b35d4f8c9b70fdc80c3dee69b1830eb01b)
>
> [camera_v2: Add a workaround to VIDIOC_MSM_ISP_AHB_CLK_CFG cmd](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2b28d7b029d628eab1501ba4b49449147e12da50)
>
> [defconfig: Disable LGE_CAM_PREVIEW_TUNE](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/91a460bb811761d474ae2983a7574c2ae4e50f08)
>
> It's a good idea to go back and see if any of those commits can be reverted later.

### Infrared:

> As of yet, we only have a single commit that helps it work better: 
> 
> [Fiddle with the IrRC driver ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1531d257ec338b2319877a34a316b8dbebd7d295)
>
> We'll need some additional adjustments to IR if we are to fix it kernel-side without depending on the rom's consumerIR hal patches.


# Fixes after Upstreaming

### Few remaining USB crashes on LG G6:

> This one was caused by vbus and power roles still trying to set properties on now-disabled power supplies on tusb422:
> 
> [Fix some general errors on G6's usb driver](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b79a557373992ff110920cc90a69e82afd66b29f)

### bcmdhd wireless driver fixes:

> These fixes help make sure that those drivers (which are used by the phones) are using the correct band names on the kernel:
> 
> [bcmdhd: Move from IEEE80211_BAND to NL80211_BAND](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1bc3d7a15f4fe43ece2b3217a864ab8e9bab2c23)
> 
> [bcmdhd_ext: Move from IEEE80211_BAND to NL80211_BAND ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/c1a774042e8b2e80840ff347b6e84c6ea2963e34)