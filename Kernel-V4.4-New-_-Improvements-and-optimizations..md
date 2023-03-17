## Improvements already done prior to this page's creation

Some improvements were already made a while back, both ported from the older source, and backported from newer kernels, such as EAS support (many commits from [this](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/7178393d4dec43295537f6b2d0e4b172c5e3f1cd) to [this](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/4019caa425b0071168a67187fcc320816c7c78ee)); [lots](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/ac1e28c768dc25fb1c2922cd8d06e1cfae284d11), [lots](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/5174cb603236823cb25e9cb825146d09cc7b7f22), [and lots of kgsl improvements](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/d5da68e71c0e4b10fcac51fa3cb0bc58075f647e); [support for LZ4 ramdisk](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2d7fa66e38b9874149ea937f704154bfaf789612); [support for lz4 on ZRAM](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/27a1e8eae107cc7f32f09bc402d4244f7d3b7d71) as well as updates for its [compressor](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/7479697ef2d080b5b9bc975a60454cb017de4daa) and [decompressor](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1c334f5f640f47541f05b9694bf2aefc50cfea70) modules, with added [support](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/ffef766a683eaa3cc3777e89677498061dd53f07) for it in the crypto subsystem; not [one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/f13f0e337ee8f5c915aca3cf25662cc238a45f6c), but [two](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/5129bcd49d20462145fedfa27aec9a4e19c3e0e6) CAF tag merges to get it on the bleeding edge of caf-4.4; [memory management optimizations](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/76ebed3c9311ca6fb4d3b9eb448839ff6b914bdd); and also some config updates such as [ARCH_HAS_FAST_MULTIPLIER](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/100fa3cd628696697953d750658e2428a84eb71a) and [compiler optimization flag adjustments](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/ba4b4340cecfd43b33a2a5ed403fd0f842f4fa23), also for [clang](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/f9da77700e2dbd9945c9994e9e9fa7d140e28f53).

Swan2000 also had some exclusive additions, namely [KCAL control](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/d48b6054362af8b5cae27ac621e133bdbd8b5ad6); [usb fast charge mode](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/95cbb525ca17fb4de4e847d78d99e03d416aa2df); [addition of an extra clock step for 8996pro](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/071b8fe4041a9ce9e019b3c3286b76fc9429f13a); [GPU/CPU/M4M undervolts](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/4b29a5acfacebf78b2bab93437d29e5cdf632b32); [A new README with more specific info on that custom branch and build steps](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/554567db4e1dc2bea01ede483aec5c98b5899bb5).

So with all that in mind, let's go over what can be added later to help optimize things further, separated by kernel type (stable branch for LOS compatibility, and Swan2000 being the fully custom kernel).

## Stable branch adjustments (which also goes into Swan2000)

* ~~Move some driver probes to async mode, slightly improving boot times.~~ - Done

Commits: A few examples are: [icnss](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/0bc5d75fc70e9a9aa6a62a202e6a2e8a1132fe3d), [msm_ion](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/041ca5dc83803884021bd630e17147d8efd6b32c) and [mdss](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/0a7eedde2d39219adc3802e5e2aed67c39a92a21).

* ~~Pull in some CFQ I/O Scheduler patches, we could use a better scheduler to help the storage's overall performance.~~ - Done, upstreaming the kernel by merging lineage's qcom_msm8998/lineage-20 branch brought many improvements to CFQ and other I/O Schedulers.


* ~~Improve the charging curve. It's way slower than 3.18 and stock for now, even on smaller batteries. Seems to trigger somewhere around 50%, where it goes from fast charging to slow charging.~~ - Done, it's not faster per se, just... different. Seems we can't go all the way up to 3000mA max, but we managed to devise a custom charging code for smb's driver on LGE that's a lot faster than what's provided by QCOM and SoMC's defaults. Related commits(these span multiple branches, as some were done post-upstream): 

>[ dts: lge: Tweak some battery temp and hysteresis props. ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/8157842e5241555184754bfdb210eafefef58d73), 
>
>[ drivers: power: qcom: Implement a way of tweaking LGE charge speeds ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/540e3d33253d4d9b25d4b00035575b15f9e8e60c), 
>
>[ dts: lge: Increase G5's SoMC typec max_curr to 2500mA to match smb ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/a34b083cf6b8e26d78a6f4c3b7791b24f7618313), 
>
>[ drivers: power: qcom: Add a new LGE_CUSTOM_CHARGE_RATES config ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/1abdd7183f46e7a9c980a9b1bfe387090f1f8ad7), 
>
>[ drivers: power: qcom: Tweak the rates a bit for V20 and G5 ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b4bec6f9781bab31d93d76d342d10cba7807a141), 
>
>[ drivers: power: qcom: Tweak rates and add batt temp compensation ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/523ddb3ae7c526274519f6ee79d53ffcb9e906ad), 
>
>[ drivers: power: qcom: Keep default icl_ma values for LGE devices. ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/83a69802f4dce1b5086caea95a2a402c8f35920c), 
>
>[ dts: lge: Clean up SoMC's thermal-engine props. ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/697b655139810604089964bf829bcd10281de686)
>
>[ "power: qcom:" + "dts: lge:" Tweak charge rates a bit more. ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/f24d1094e5588fd4e8f96a1635d7b95a39a085ff)
>
>[ "power: qcom:" + "dts: lge:" Rework charging and temp readings. ](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/449f1fb1d66e0b3649561aa3c57a90944fb18d6c).

* Fix G5's charging speeds. According to some logs, the current seldom goes beyond 500mA on a wall charger.

* ~~Introduce support for VDSO32 (slightly improves performance and battery life on ARM64, and was also supported on LGE 3.18 kernels)~~ - Done

~Commits: Basically everything from [this one](278f87ea623ff8bc101ecd8656c4ccf1349ac2e1) to [this one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/d5935db306f468ff39da845f6b5267a07286b6be)~ Those commits aren't valid anymore, since VDSO32 came as part of 4.4-new's upstream to 4.4-302 by merging Lineage's qcom_msm8998/lineage-19.1 branch.

* ~~Get improved memory and string subroutines from arm's optimized routines to prevent having to backport and extensively test those from newer kernels for newer SoCs.~~ - Done.

Commits: From [this](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/15482a60dde3a49b65cb05b53e887f14bc033471) to [this](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2cf99390f1e52c2a92a5e8034c2d3a5f8025663f).

* More to come...

## Swan2000-exclusive adjustments (which includes things that conflict with LOS's guidelines)

* ~~Update the undervolt curve of the CPU and GPU and add the possibility of toggling unsafe undervolts through a kernel CONFIG.~~ - Done in [this commit](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b3398e97f1a1897395cef9296d50b5f5fa096cbb).

* ~~Add some ARM routine optimizations, such as the ones from [xiaomi vayu](https://github.com/Jebaitedneko/android_kernel_xiaomi_vayu/commits/backport-arm64-opti).~~ - No need, the optimized routines and general backports we got from xiaomi's custom 4.4 8996/8998 kernels don't need much extra porting and are far safer to use because of that. Here's a list of them:

>[ashmem backport from 4.19](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/eb027e079a6e0aa7328c6d03a5bdf95273c20277)

>[ashmem build fix for 4.4](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/19862952a878a9b1f270ec0391a8113a2f5e7d6e)

>[optimized strncmp](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/15482a60dde3a49b65cb05b53e887f14bc033471)

>[optimized strlen](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/96e5881c550976790963b65da3decd2452bee4f9)

>[optimized strcmp](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/f8e1bcafb649a19482ab9e72515e73061911e601)

>[optimized memcmp](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/77c41c0d11eccde1fb8218cc115494211ad1fd8b)

>[prefetch on memmove and copy_template](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/315393dbaa77d60896be63f1351e9a90ea4b48d0)

>[NEON optimized memchr](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/3ac15b33a01710306b1a8e6ad7bcbdac6e901c7b)

>[NEON optimized strrchr](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/6c5f9fe7302721fb8bdb767855239673567255b0)

>[NEON optimized strchr](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/71fe9f3446e9e8d338d755fbf1f17c05ea32ef15)

>[NEON glue layer to enable the commits behind this one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2cf99390f1e52c2a92a5e8034c2d3a5f8025663f)

* ~~Cherry-pick certain performance-improving commits known to be stable from kerneltoast, with some examples being [this](https://github.com/SilverQueen-Project-Development/android_kernel_xiaomi_mido/commit/73641285fcaeea49e6feb080dfe230230d80a7cc), [this](https://github.com/projects-nexus/nexus_kernel_xiaomi_gauguin/commit/210a477fc860a1b29c7fcb4355d17b181cf3f74c) and [this](https://github.com/dotOS-Devices/kernel_xiaomi_sm8250/commit/45c130ae9e360ae01e57e0f76ea3d06df0752830). Some general improvements were already cherry-picked, but not these ones... yet, as they need some backporting.~~ - Done, although only [one](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/103cd5919f97a) of those has tangible benefits for our platform.

* ~~Try backporting some of the commits from this [V40 source](https://github.com/EmanuelCN/android_kernel_lge_sdm845/commits/twelve).~~ - Done, though only a small subset of commits could be added, most of the others required a big restructuring. Here's most of what could be brought over:

>[pagevec optimization](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/76ebed3c9311ca6fb4d3b9eb448839ff6b914bdd)

>[parallel kgsl initialization](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/d5da68e71c0e4b10fcac51fa3cb0bc58075f647e)

>[selinux perf improvements](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/7e67aa242fed095ed7c96353c66a9b1e78a325c3)

>[use kthread buffers on stack instead of heap](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/4377256a4fb42556a35b05e92b63c17877d297c5)

>[use kmem_cache_pool on kernfs open_node/file structs](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b465d911467f346b6931f477aad6dcb4d13aeb58)

>[use kmem_cache_pool on sdcardfs sdcardfs_file_info](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/01c1f165456a1acbe4b8db4ae12222d7a67f882c)

* More to come...