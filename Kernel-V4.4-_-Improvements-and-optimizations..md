# Improvements and general optimizations to be done in 4.4

This section is dedicated to the improvements we are going to make on the kernel's source, so while not being directly related to bug fixing, those are still useful things to track, since we might need to revert them later.

## Stable + Dev branches (also goes into Swan2000)

***

* ~~Build using OPTIMIZE_FOR_PERFORMANCE (O2), the default for the standard linux kernel, instead of OPTIMIZE_FOR_SIZE (Os).~~ - Done, but doesn't work well, so it was dropped

[Here's](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b6a9597a40241b4d0acae66f392f5152c466ad72) the commit with that optimization.

***

* Pull in some CFQ I/O Scheduler patches, we could use a better scheduler to help the storage's overall performance.

***

* ~~Try to support F2FS. It's a good alternative to EXT4, being faster and just as safe these days.~~ - Dropped, 4.9 is the bare minimum for decent F2FS support.

***

* Improve the charging curve. It's way slower than 3.18 and stock for now, even on smaller batteries. Seems to trigger somewhere around 50%, where it goes from fast charging to slow charging.

***

* ~~Pull in EAS (Energy-Aware Scheduling). 3.18 has it, and 4.4 might become even more responsive with it.~~ - Done. 

Commits (the most relevant ones): 

[Commit 1](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/cc0da6bf4ca844a60845a97c371c85c800118b61)

[Commit 2](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/e718f905bde4e60cbf06467124a0456e4f5eb114)

[Commit 3](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/0f1365d4b892cc942ae71d952936cec0b16784d9)

[Commit 4](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/20dd169a53c0d0a9ac3aa146e6b1f9fc8d1ddc02) 

[Commit 5](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/a25ee3ca50264e1324b53c42bbf7be40516e371f)

***

* ~~Update the energy model for both msm8996 and msm8996pro with the help of freqbench~~ - Partially done. 8996 has its new model, but 8996pro wasn't able to run freqbench yet, so we're assuming some values for the time being. 

Commits: 

[Commit 1](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/b6052ef03b8c61c501a665cd782cc3c77b0c954f)

[Commit 2](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/dcf9ae2c49473b005c29fe257baacd0c1eadb278)

***

* ~~Enable the LZ4 compression algorithm for ZRAM, we're currently using LZO which is much slower.~~ - Done, although the kernel will still default to LZO, giving rom devs and users the choice to use LZ4. 

[Here's](
https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/539d8bc35df67c1d512c7d785e65d0eebade91f9) the commit, in case it needs to be removed for LOS official, although it doesn't break any of their rules: 


***

* ~~After we get audio working -> Update the lge dai link registration based on their [msm8998 sources](https://github.com/jcadduono/android_kernel_lge_msm8998/blob/lge_opensource/sound/soc/msm/msm8998.c#L7279)~~ - Done

[Commit](https://github.com/LGE-G5-G6-V20/msm8996_lge_kernel/commit/2a00545ff4b70c68cd2b01058c2ba1a4b0e8f00b)

***

* More to come...

***


## Swan2000-exclusive adjustments (includes potentially unsafe optimizations, and things that conflict with LOS official guidelines)

***

* ~~Add more clock steps on msm8996pro's little cluster. It has a massive jump from 1593MHz all the way up to 2188MHz.~~ - Done in the previous tree, added the intermediate step of 1785MHz that is already available on the kernel's source and was just unused. [Commit](https://github.com/stendro/msm8996_lge_kernel/commit/3edc9ccfe9f004412b85136beca0eea03639fd42).

***

* Update the undervolt curve of the CPU and GPU. -60mV across the board on all Kryo cores appears to be stable on both Swan 3.18 and mk2000 3.18, but we might bring it down to -50mV to be even safer (and because stock already has around -30mV on the highest clocks). The GPU on the other hand, can be seriously undervolted thanks to qcom's ceiling voltages of 1065mV on the 8996pro's highest clock of 652MHz for example (and the SoC sets a voltage that's way lower than that). On that same clock speed, even a ceiling of 860mV is considered stable, only really showing artifacts when going below 815mV.

***

* Add some ARM routine optimizations, such as the ones from [xiaomi vayu](https://github.com/Jebaitedneko/android_kernel_xiaomi_vayu/commits/backport-arm64-opti).

***

* Cherry-pick certain performance-improving commits known to be stable from kerneltoast, with some examples being [this](https://github.com/SilverQueen-Project-Development/android_kernel_xiaomi_mido/commit/73641285fcaeea49e6feb080dfe230230d80a7cc), [this](https://github.com/projects-nexus/nexus_kernel_xiaomi_gauguin/commit/210a477fc860a1b29c7fcb4355d17b181cf3f74c) and [this](https://github.com/dotOS-Devices/kernel_xiaomi_sm8250/commit/45c130ae9e360ae01e57e0f76ea3d06df0752830).

***

* Get some memory optimization commits, such as [this one](https://github.com/EmanuelCN/android_kernel_lge_sdm845/commit/2846c2592bcba3fda9cd2508a0d6f521b202dc49)

***

* Possibly add kerneltoast's SimpleLMK to help with memory management, assuming we can benefit from it.

***

* It might be possible to backport some of the commits from this [V40 source](https://github.com/EmanuelCN/android_kernel_lge_sdm845/commits/twelve).

***

* ~~Add 900mA USB fast charging (on usual USB ports like a PC/laptop)~~ - Done in the previous tree, on [this commit](https://github.com/stendro/msm8996_lge_kernel/commit/bf976f114fbda4b07d96d8c2990d8c6909c177f1).

***
