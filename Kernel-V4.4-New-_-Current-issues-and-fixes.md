# Issues

* ~Audio over HDMI doesn't work: Audio gets routed to the phone's speakers instead. Happens on V20 and G5~ - Fixed, see the `Fixes` section below.

* ~~Camera doesn't work: It's close, but still fails when trying to actually use it. Seems to be something on ISP.~~ - Fixed, for the V20 and G6 at least. Details in the `Fixes` section below.

* ~~Infrared Blaster: It's in the "almost works" territory ever since 3.18 got updated. Currently we have some minor improvements to it in the form of suspend/resume routines that not only improve power consumption, but also help it work a bit better at sending signals.~~ - Fixed (finally!). Details in the `Fixes` section below.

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

> That one was a rather simple fix, we only had to remove some sink widgets by cherry-picking this:
> 
> [ qdsp6v2: Remove MM28 and MM29 for record usecase ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/c68e1663677e)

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
> [Fix some general errors on G6's usb driver](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/24ba060acfec23140b7fa4181fe51e7365692076)

### bcmdhd wireless driver fixes:

> These fixes help make sure that those drivers (which are used by the phones) are using the correct band names on the kernel:
> 
> [bcmdhd: Move from IEEE80211_BAND to NL80211_BAND](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/86bee667778ee04c34e56137b171ef908528165b)
> 
> [bcmdhd_ext: Move from IEEE80211_BAND to NL80211_BAND](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/ae1301097ce777ef53f701c788fc4abbe9ba2a15)

### Minor fixups on USB code:

> USB isn't perfect yet. Charging is too slow compared to 3.18, and we have a few leftover issues to iron out. So far there are the following fixes:
>
> [drivers: power: qcom: Remove CONFIG_LGE_PM parallel psy rename](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/a5f4e6b26e12476cfd6ce236b063212d484a3ce9)

### crypto engine driver probe fixes:

> This issue has been around since 4.4's early days. But since it wasn't as critical as the other major subsystems like USB, Audio, Camera, etc. It was ignored until we upstreamed the kernel in order to comply with lineage's requirements for official support. One of the requirements is that encryption has to work (File-Based Encryption, more specifically), and the kernel needs a working crypto engine for that to happen.
> 
> Our issue lied on the fact that the two available drivers `QCE` and `Qcrypto` were enabled, and assigned the same `qcrypto` driver name on the kernel, which resulted in QCE failing to probe, and `Qcrypto` right after since QCE was already registered as qcrypto. This, in turn, led us to disable QCE since our platform's Qcrypto driver already has a QCE implementation of its own. The following commits made a few cleanups to the crypto drivers, and disabled QCE so that we could use Qcom's Qcrypto driver:
>
> [crypto: msm: make qcrypto and qcedev independent of DEBUG_FS](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/799bc07e0d8008759fe580a177fd77040c05cb05)
> 
> [defconfig: Disable CONFIG_CRYPTO_DEV_QCE](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/a2a776df373f58e1b6bdb017120d26454d770be2)
>
> #### Additional notes on crypto:
> By fixing the registration issue, the kernel logs now give the impression that part of the crypto engine is failing to probe, however, it actually seems to probe just fine. This happens because QCE fails in the beginning but Qcrypto successfully probes right after, so qce failing first is not an issue. The logs look like this:
>
> > qce 660000.qcedev: Qualcomm Crypto 5.3.1 device found @0x660000 `[probe fails for this driver]`
> >
> > `*messages about qce failing and other unrelated kernel drivers*`
> > 
> > qcrypto 660000.qcrypto: Qualcomm Crypto 5.3.1 device found @0x660000 `[probe succeeds on this one]`

### G5's i2c issues on HDMI 

> The G5 was plagued with i2c issues throughout 4.4, and HDMI was no exception, with slimport7816 throwing multiple `i2c-msm-v2 757a000.i2c: NACK: slave not responding` errors. Those were sorted out by modernizing the drivers, removing unused stuff and fixing gpio, all of which was done by three commits:
>
> [ video: slimport: Remove unused drivers from LG ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/68f86cb5a160744e3fc7a707728d24b687180898)
> 
> [ dts: lge: Remove superfluous mdss_hdmi_tx node ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/76f3b1d73c2cf6f48f09dbccec163bca9d7c6d15)
> 
> [ video: slimport: anx7816: Clean up and fix gpio ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/be534d1f1f275108a2647090fcc73e5637b55e1d)


### G5's Volume up button not working

> This one turned out to be relatively small, only needing a few tweaks to our device trees to remove duplicate nodes and definitions that are already present on qcom's dts files such as msm8996-mtp:
>
> [ dts: lge: Cleanup gpio keys ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b6ac08864c9909ed10567bbc6552ce8cf51ad452)

### Infrared blaster getting stuck (ever since 3.18)

> No wonder it was an issue for so long. The infrared was broken by some updates to binder_alloc. Namely adjustments that touched page_update, vma and memmap logic, which handle how binder structs are allocated and freed in memory.
> 
> Note: This might receive some improvements later, as the current patch isn't that clean and possibly adjusts way more code than it should.
>
> [ drivers: android: Patch some binder_alloc sections to fix IR ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b18bb7d50e01034bd4f92d9b43948c426eb76765)

### Display static on officially unlocked US996 models

> This happened because us996 builds assumed the device was unlocked with the dirtysanta exploit, while in fact us996 is the only v20 model that can (or rather, could) have its bootloader officially unlocked, removing the need for any display patches needed by models unlocked via the exploit. At the end of the day, separating US996 into two separate variants with and without the dirtysanta fix-ups solved the problem, since Lineage now has separate trees for those as well.
>
> [defconfig: Separate officially unlocked US996 and Dirtysanta US996](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/48119f2a1331f479984180828685fa840ff4798e)