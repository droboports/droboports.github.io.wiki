This page is just a scrapbook of notes from my dissections of the DroboFS. The content can be changed/removed without notice.

## Hardware

The best disassembly of the FS I could find on the web is on a [chinese website](http://storage.it168.com/a2010/1106/1122/000001122793_all.shtml). There I found the best picture so far of the [motherboard](http://image20.it168.com/201011_0x0/319/5c9a4d1ded0e3718.JPG). With a little help from Google Translate, this is what I gathered:

* CPU: Marvell MV78200-A1 [product family page](http://www.marvell.com/embedded-processors/discovery-innovation/applications.jsp), [data sheet](http://www.marvell.com/embedded-processors/discovery-innovation/assets/HW_MV78200_OpenSource.pdf). This is a dual-core ARMv5TE processor (more specifically, an [ARM926EJ-S](http://en.wikipedia.org/wiki/ARM9E#ARM9E-based_cores)). It runs at 800 MHz.
* Memory: Hynix H5PS1G63EFR-S5C [product page](http://www.skhynix.com/products/consumer/view.jsp?info.ramKind=03&amp;info.serialNo=H5PS1G63EFR&amp;posMap=consumerDDR2), [data sheet](http://www.skhynix.com/inc/pdfDownload.jsp?path=/datasheet/pdf/dram/H5PS1G63EFR(Rev1.2).pdf). Those are DDR2-667, 1 Gb modules, the FS has four of them.
* Network: Marvell 88E1116R-NNC1 [product page](http://www.marvell.com/transceivers/alaska-gbe/index.jsp), [data sheet](http://www.marvell.com/transceivers/assets/88E1116R_Technical_Product_Brief.pdf). This chip is able to drive up to 4 gigabit ports.
* Disk controller: Marvell 88SX7042-BDU1. PCI-e supporting SATA-II.
* Flash memory: Spansion S29GL512P11TFI01 [product family page](http://www.spansion.com/Products/Parallel-Flash/Pages/Spansion%20GL.aspx#SPEC), [data sheet](http://www.spansion.com/Support/Datasheets/S29GL-N_00.pdf). This is a 512 Mbit chip, i.e., 64 MB.

## Overall design

The MV78200 is a dual-core processor, but not in the desktop PC sense. Each CPU operates completely independent from each other, and can only communicate through specifically defined shared memory areas. In other words, the FS cannot use both cores for the same OS. The FS uses the two cores in the following way: one core is used to implement the BeyondRAID algorithm, and runs VxWorks; the other core runs Linux, and provides all the higher level services and apps (Samba, AFP, NFS, DroboApps, etc). This design is confirmed by the output of [DroboFS_dmesg dmesg] and the serial consoles output.

## Motherboard

```
# cat /proc/board_type 
DB-MV78200-A-BP
```

## CPU

```
# cat /proc/cpuinfo 
Processor	: ARM926EJ-S rev 0 (v5l)
BogoMIPS	: 799.53
Features	: swp half thumb fastmult vfp edsp 
CPU implementer	: 0x41
CPU architecture: 5TE
CPU variant	: 0x1
CPU part	: 0x926
CPU revision	: 0
Cache type	: write-back
Cache clean	: cp15 c7 ops
Cache lockdown	: format C
Cache format	: Harvard
I size		: 32768
I assoc		: 4
I line length	: 32
I sets		: 256
D size		: 32768
D assoc		: 4
D line length	: 32
D sets		: 256

Hardware	: Feroceon-MV78XX0
Revision	: 0000
Serial		: 0000000000000000
```

## Memory

```
# cat /proc/meminfo 
MemTotal:       189028 kB
MemFree:          7020 kB
Buffers:         11068 kB
Cached:          68692 kB
SwapCached:          0 kB
Active:         129352 kB
Inactive:        38780 kB
SwapTotal:      262136 kB
SwapFree:       262104 kB
Dirty:               0 kB
Writeback:           0 kB
AnonPages:       88404 kB
Mapped:          16016 kB
Slab:             9044 kB
SReclaimable:     3712 kB
SUnreclaim:       5332 kB
PageTables:        936 kB
NFS_Unstable:        0 kB
Bounce:              0 kB
CommitLimit:    356648 kB
Committed_AS:   228748 kB
VmallocTotal:   647168 kB
VmallocUsed:    239152 kB
VmallocChunk:   376828 kB

# cat /proc/swaps 
Filename				Type		Size	Used	Priority
/mnt/DroboFS/swapfile                   file		262136	32	-1
```

## Serial consoles

There are two serial consoles. One for the vxWorks core, one for the Linux core. Both are TTL (i.e., 3.3V), and run at 115200 baud.

The vxWorks console is labeled `J4` on the motherboard. The Linux console is labeled `J5`. They are side-by-side, close to the lower right edge of the board when looking at the CPU side with the LEDs on the right. The pinout is [Vcc|Rx|Tx|Gnd], i.e., ground is the right-most pin.

![Location of serial ports on the DroboFS motherboard](http://i.imgur.com/hWPbahJ.jpg)