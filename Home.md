The latest configuration file for GlobeSurferIII/3+ support can be found at:
https://gist.github.com/sbach/fd0fd52e50e7ef5fa13b


Using OpenWRT 15.05 with some more tweaks, GlobeSurferIII booted an initramfs image
	
	BusyBox v1.23.2 (2015-07-06 01:42:58 CEST) built-in shell (ash)
	
	_______                     ________        __
	|       |.-----.-----.-----.|  |  |  |.----.|  |_
	|   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
	|_______||   __|_____|__|__||________||__|  |____|
			|__| W I R E L E S S   F R E E D O M
	-----------------------------------------------------
	CHAOS CALMER (Chaos Calmer, r46177)
	-----------------------------------------------------
	* 1 1/2 oz Gin            Shake with a glassful
	* 1/4 oz Triple Sec       of broken ice and pour
	* 3/4 oz Lime Juice       unstrained into a goblet.
	* 1 1/2 oz Orange Juice
	* 1 tsp. Grenadine Syrup
	-----------------------------------------------------
	root@OpenWrt:/# cat /proc/cpuinfo
	system type             : Broadcom BCM5354
	machine                 : Option GlobeSurfer III
	processor               : 0
	cpu model               : Broadcom BMIPS3300 V2.9
	BogoMIPS                : 239.61
	wait instruction        : yes
	microsecond timers      : yes
	tlb_entries             : 32
	extra interrupt vector  : yes
	hardware watchpoint     : no
	isa                     : mips1 mips2 mips32r1
	ASEs implemented        : mips16
	shadow register sets    : 1
	kscratch registers      : 0
	package                 : 0
	core                    : 0
	VCED exceptions         : not available
	VCEI exceptions         : not available
	
	root@OpenWrt:/# cat /proc/mtd
	dev:    size   erasesize  name
	mtd0: 00040000 00020000 "boot"
	mtd1: 00000094 00000094 "openrg"
	mtd2: 01f9ff6c 00020000 "firmware"
	mtd3: 00000970 00000970 "loader"
	mtd4: 000ea274 00020000 "linux"
	mtd5: 01eb536c 00020000 "rootfs"
	mtd6: 01b80000 00020000 "rootfs_data"
	mtd7: 00020000 00020000 "nvram"
	root@OpenWrt:/#

The partitions need to be check for consistency.