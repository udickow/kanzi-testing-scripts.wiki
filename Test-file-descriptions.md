# Description and some compression ratios of each of the 30 test files

The first 5 files in the set come from standard compression benchmarks.

The rest are more or less private files of personal interest, often highly repetitive in various ways, allowing much higher compression ratios than the standard benchmark files, especially if other than default compression options are selected.

## enwik7

First 10 million bytes of enwik8.

Some compression ratios (here and in all of the below sorted in increasing order using the exact numbers without rounding):

* 2.7 gzip -9
* 3.4 bzip2
* 3.6 zstd --ultra -22
* 3.7 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 4.0 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 4.2 kanzi -x64 -b 64m -l 6
* 4.3 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 4.3 bzip3
* 4.4 7za a -m0=ppmd:mem=28:o=14
* 4.8 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 4.8 kanzi -x64 -b 64m -l 9
* 4.8 zpaq a ... -m56

## enwik8

First 100 million bytes of the [English Wikipedia dump on Mar. 3, 2006](http://www.mattmahoney.net/dc/textdata.html).

Some compression ratios:

* 2.7 gzip -9
* 3.4 bzip2
* 3.9 zstd --ultra -22
* 4.0 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 4.3 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 4.6 kanzi -x64 -b 64m -l 6
* 4.6 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 4.7 7za a -m0=ppmd:mem=31:o=32
* 4.8 bzip3 -b256
* 5.2 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 5.2 kanzi -x64 -b 96m -l 9
* 5.2 zpaq a ... -m58

## silesia

Single 202.1 MiB file *silesia.tar* created by GNU tar 1.34 with the command `tar cf ../silesia.tar *` in a directory containing the 12 files of the [Silesia corpus](http://www.mattmahoney.net/dc/silesia.html).  The files were thus packed in alphabetical order, getting my username etc packed too, so this unfortunately won't match byte-for-byte the Silesia tests of other users:
```
$ tar tvf silesia.tar
-rw-r--r-- ukd/ukd    10192446 2024-12-12 21:04 dickens
-rw-r--r-- ukd/ukd    51220480 2024-12-12 21:04 mozilla
-rw-r--r-- ukd/ukd     9970564 2024-12-12 21:04 mr
-rw-r--r-- ukd/ukd    33553445 2024-12-12 21:04 nci
-rw-r--r-- ukd/ukd     6152192 2024-12-12 21:04 ooffice
-rw-r--r-- ukd/ukd    10085684 2024-12-12 21:04 osdb
-rw-r--r-- ukd/ukd     6627202 2024-12-12 21:04 reymont
-rw-r--r-- ukd/ukd    21606400 2024-12-12 21:05 samba
-rw-r--r-- ukd/ukd     7251944 2024-12-12 21:05 sao
-rw-r--r-- ukd/ukd    41458703 2024-12-12 21:05 webster
-rw-r--r-- ukd/ukd     8474240 2024-12-12 21:05 x-ray
-rw-r--r-- ukd/ukd     5345280 2024-12-12 21:05 xml
```
Some compression ratios:

* 3.1 gzip -9
* 3.9 bzip2
* 4.0 zstd --ultra -22
* 4.2 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 4.3 kanzi -x64 -b 64m -l 6
* 4.4 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 4.4 xz -T1 --lzma2=preset=9e,dict=256MiB
* 4.4 7za a -m0=ppmd:mem=28:o=14
* 4.5 bzip3
* 5.1 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 5.1 kanzi -x64 -b 64m -l 9
* 5.1 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 5.3 zpaq a ... -m56

## bible

[World English Bible](https://en.wikipedia.org/wiki/World_English_Bible) in 4.3 MiB file *web.txt* from this [encode.su thread](https://encode.su/threads/4314-World-English-Bible-benchmark-results).

Some compression ratios:

* 3.4 gzip -9
* 4.5 zstd --ultra -22
* 4.6 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 4.8 bzip2
* 5.2 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 5.5 kanzi -x64 -b 64m -l 6
* 5.6 bzip3
* 5.6 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 5.6 7za a -m0=ppmd:mem=28:o=14
* 6.3 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 6.4 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 6.4 zpaq a ... -m56
* 6.5 kanzi -x64 -b 64m -l 9

## calgary

[Calgary Corpus](https://en.wikipedia.org/wiki/Calgary_corpus) 3.0 MiB tar file in old V7 format created by unpacking all 18 files in the [downloadable full set](https://corpus.canterbury.ac.nz/descriptions/#calgary), removing paper3-6 and packing them in alphabetical order with a tar command that forces owner and group to 0 (root):
```
$ tar -c --owner=0 --group=0 --format=v7 -f ../calgary14-root-v7.tar *

$ sha256sum ../calgary14-root-v7.tar
df99d2530d1761ea6bc639983177c9ab5dbb2beb1285eb1570134ff5b62bdc3d  ../calgary14-root-v7.tar

$ tar tvf ../calgary14-root-v7.tar
-rw-r--r-- 0/0          111261 1991-07-15 03:55 bib
-rw-r--r-- 0/0          768771 1991-07-15 03:55 book1
-rw-r--r-- 0/0          610856 1991-07-15 03:56 book2
-rw-r--r-- 0/0          102400 1991-07-15 03:56 geo
-rw-r--r-- 0/0          377109 1991-07-15 03:56 news
-rwxr--r-- 0/0           21504 1991-07-15 03:56 obj1
-rw-r--r-- 0/0          246814 1991-07-15 03:56 obj2
-rw-r--r-- 0/0           53161 1991-07-15 03:56 paper1
-rw-r--r-- 0/0           82199 1991-07-15 03:56 paper2
-rw-r--r-- 0/0          513216 1991-07-15 03:57 pic
-rw-r--r-- 0/0           39611 1991-07-15 03:57 progc
-rw-r--r-- 0/0           71646 1991-07-15 03:57 progl
-rw-r--r-- 0/0           49379 1991-07-15 03:57 progp
-rw-r--r-- 0/0           93695 1991-07-15 03:57 trans
```
So still not an "official" single-file version but closer to being reproducible than the silesia.tar above.

Some compression ratios:

* 3.1 gzip -9
* 3.7 zstd --ultra -22
* 3.7 bzip2
* 3.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 3.8 xz -T1 --lzma2=preset=9e,dict=256MiB
* 3.9 kanzi -x64 -b 64m -l 6
* 3.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 4.0 bzip3
* 4.2 7za a -m0=ppmd:mem=31:o=32
* 4.6 kanzi -x64 -b 64m -l 9
* 4.6 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 4.8 zpaq a ... -m56

## tar-etc

Private 42.2 MiB tar-backup of a Fedora 36 Linux /etc directory tree:
```
$ tar tvf etc-fc36.tar.xz | sort -nk3 | tail
-rw-r--r-- root/root    461327 2021-07-22 16:35 etc/gconf/schemas/desktop_gnome_interface.schemas
-r--r--r-- root/root    488792 2023-07-30 10:55 etc/pki/ca-trust/extracted/pem/objsign-ca-bundle.pem
-rw-r--r-- root/root    578094 2022-01-20 23:50 etc/ssh/moduli
-rw-r--r-- root/root    589509 2023-07-30 10:52 etc/selinux/targeted/contexts/files/file_contexts.bin
-rw-r--r-- root/root    615623 2022-01-20 08:04 etc/gconf/schemas/desktop_gnome_url_handlers.schemas
-r--r--r-- root/root    636949 2023-07-30 10:55 etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt
-rw-r--r-- root/root    640012 2022-07-06 19:52 etc/brltty/Contraction/zh-tw.cti
-rw-r--r-- root/root    701745 2022-07-20 09:53 etc/services
-rw-r--r-- root/root   3585516 2023-07-30 10:52 etc/selinux/targeted/policy/policy.33
-r--r--r-- root/root  12006688 2023-07-30 10:56 etc/udev/hwdb.bin
```
Some compression ratios:

*  5.3 gzip -9
*  6.8 bzip2
*  7.6 kanzi -x64 -b 64m -l 6
*  7.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
*  7.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
*  8.7 7za a -m0=ppmd:mem=28:o=14
*  8.7 zstd --ultra -22
*  8.8 bzip3
*  9.6 xz -T1 --lzma2=preset=9e,dict=256MiB
* 11.8 zpaq a ... -m56
* 11.8 kanzi -x64 -b 64m -l 9
* 11.8 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX

## bashref

The [GNU Bash 5.2.15 HTML reference manual bashref.html](https://git.savannah.gnu.org/cgit/bash.git/tree/doc/bashref.html?id=ec8113b9861375e4e17b3307372569d429dec814) (866233 bytes, sha256sum ce6db10b4cea6fd97ac89253e002a4bbc03bdb232c1636e17f8aa17ef978ea14).

Some compression ratios:

* 5.0 gzip -9
* 6.2 zstd --ultra -22
* 6.4 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 7.1 bzip2
* 7.2 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 7.3 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ
* 7.5 kanzi -x64 -b 64m -l 6
* 7.6 bzip3
* 7.6 kanzi -x64 -b 64m -l 7
* 7.7 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 8.2 7za a -m0=ppmd:mem=28:o=14
* 8.4 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 8.7 kanzi -x64 -b 64m -l 9
* 8.7 kanzi -x64 -b 64m -t TEXT -e TPAQX
* 8.9 zpaq a ... -m56

## spilres

Highly compressible 1074558 byte HTML file res-20170715-dmbs2.html attached in compressed form with a different name in the top of [kanzi-cpp issue 17](https://github.com/flanglet/kanzi-cpp/issues/17).  Contains tables of the details of section 2 of the B final in the [Danish Bridge](https://www.bridgefestival.dk/) Open pairs mastership tournament in 2017.  10 random lines from the 21999 line file:
```
$ bzcat res-20170715-dmbs2.html.bz2 | shuf | head
      <td align="CENTER"><IMG SRC="H.gif" ALT="H">6&nbsp;&nbsp;</td>
      <td align="LEFT">V 4KL</td>
      <td NAME="20263" align="LEFT" bgcolor="#f7f7f7">&nbsp;51&nbsp;</td>
      <td NAME="20252" align="LEFT" bgcolor="#f7f7f7">&nbsp;40&nbsp;</td>
    <tr >
      <td align="CENTER"><IMG SRC="S.gif" ALT="S">5&nbsp;&nbsp;</td>
    <tr >
      <td align="RIGHT" bgcolor="#f7f7f7">3&nbsp;</td>
      <td align="RIGHT">100&nbsp;</td>
      <td NAME="20281" align="LEFT" bgcolor="#f7f7f7">&nbsp;69&nbsp;</td>
```
Some compression ratios:

* 18.2 gzip -9
* 42.2 zstd --ultra -22
* 46.2 kanzi -x 64 -b 64m -l 7
* 46.2 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 46.2 zpaq a ... -m46
* 47.2 7za a -m0=ppmd:mem=31:o=32
* 48.5 bzip3
* 49.6 bzip2
* 52.7 kanzi -x64 -b 64m -l 9
* 54.7 zpaq a ... -m56
* 59.5 kanzi -x64 -b 64m -l 6
* 60.1 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 60.7 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ
* 63.7 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 67.5 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 68.1 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ

Note how the [Burrows-Wheeler Transform](https://en.wikipedia.org/wiki/Burrows%E2%80%93Wheeler_transform) shines on this file and the two next ones.  The smallest compressed version is made by `kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ` at only 77.4% the size of the kanzi level 9 size, with the zpaq version being less than 4% smaller than the kanzi level 9 one.

## boot39

6.0 MiB 68306 line highly redundant Fedora 39 Linux /var/log/boot.log file with systemd messages from several hundred boots:
```
$ xzcat boot-CENSORED.log.xz | sort | uniq -c | sort -nr | head
    741 [  OK  ] Finished modprobe@dm_mod.service - Load Kernel Module dm_mod.
    741          Starting modprobe@dm_mod.service - Load Kernel Module dm_mod...
    737 [  OK  ] Finished modprobe@loop.service - Load Kernel Module loop.
    737          Starting modprobe@loop.service - Load Kernel Module loop...
    390 [  OK  ] Reached target paths.target - Path Units.
    390 [  OK  ] Reached target basic.target - Basic System.
    390 [  OK  ] Finished modprobe@fuse.service - Load Kernel Module fuse.
    390 [  OK  ] Finished modprobe@configfs.service - Load Kernel Module configfs.
    390          Starting modprobe@fuse.service - Load Kernel Module fuse...
    390          Starting modprobe@configfs.service - Load Kernel Module configfs...

$ xzgrep -c -- --- boot-CENSORED.log.xz
195

$ xzcat boot-CENSORED.log.xz | sort | uniq -c | sort -nr | head -1 | cat -A
    741 [^[[0;32m  OK  ^[[0m] Finished ^[[0;1;39mmodprobe@dm_mod.service^[[0m - Load Kernel Module dm_mod.^M^M$
```
The final `cat -A` shows that the lines are colored/enhanced with ANSI escape sequences.

Some compression ratios:

*  21.5 gzip -9
*  83.9 bzip2
*  91.3 7za a -m0=ppmd:mem=31:o=32
* 150.2 kanzi -x64 -b 64m -l 4
* 150.4 kanzi -x64 -b 64m -l 8
* 170.8 kanzi -x64 -b 64m -l 9
* 176.1 zpaq a ... -m56
* 196.6 kanzi -x64 -b 64m -l 7
* 200.1 bzip3
* 223.3 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQ
* 226.9 zstd --ultra -22
* 233.4 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 252.0 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 252.9 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 253.2 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 261.8 zpaq a ... -m46
* 273.8 kanzi -x64 -b 64m -l 5
* 311.7 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ
* 323.3 kanzi -x64 -b 64m -l 6
* 352.1 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 411.4 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 415.2 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX

The BWT in kanzi level 5-6 (and 7) make them significantly better for this file than level 9.

Level 6 almost half the size of level 9, best kanzi almost two and half times smaller than level 9.

## boot30

24.1 MiB 360609 line highly redundant Fedora 30 Linux /var/log/boot.log file merge with systemd messages from 1446 boots:
```
$ xzcat boot-HOSTNAME-fc30big.log.xz | sort | uniq -c | sort -nr | head -15
   2892 [  OK  ] Started Setup Virtual Console.
   2892 [  OK  ] Reached target Paths.
   2892 [  OK  ] Reached target Basic System.
   2892          Starting Setup Virtual Console...
   2891 [  OK  ] Started CUPS Scheduler.
   1474 [  OK  ] Reached target Remote File Systems (Pre).
   1474 [  OK  ] Reached target Remote File Systems.
   1447 [  OK  ] Started Load/Save RF Kill Switch Status.
   1447          Starting Load/Save RF Kill Switch Status...
   1446 [  OK  ] Stopped target Timers.
   1446 [  OK  ] Stopped target System Initialization.
   1446 [  OK  ] Stopped target Switch Root.
   1446 [  OK  ] Stopped target Swap.
   1446 [  OK  ] Stopped target Sockets.
   1446 [  OK  ] Stopped target Slices.

$ xzgrep -c -- --- boot-HOSTNAME-fc30big.log.xz
1446
```
Like in the previous file, each line is colored/enhanced with ANSI escape sequences.

Some compression ratios:

*   1.4 kanzi -x64 -b 64m -t RLT+TEXT -e NONE
*   2.4 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e NONE
*  38.4 gzip -9
*  49.9 zpaq a ... -m46
*  55.0 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e NONE
*  62.7 kanzi -x64 -b 64m -l 8
*  67.1 kanzi -x64 -b 64m -l 9
*  67.1 kanzi -x64 -b 64m -t RLT+TEXT -e TPAQX
*  68.0 kanzi -x64 -b 64m -t TEXT+ROLZ -e NONE
*  72.2 7za a -m0=ppmd:mem=31:o=32
*  74.7 kanzi -x64 -b 64m -l 4
*  74.7 kanzi -x64 -b 64m -t TEXT+PACK+ROLZ -e NONE
*  77.4 zpaq a ... -m56
*  78.7 bzip2
*  89.8 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQ
*  94.5 zstd --ultra -22
*  95.2 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 105.4 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 105.5 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 106.0 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 106.8 bzip3
* 118.3 bzip3 -b256
* 125.3 kanzi -x64 -b 64m -l 7
* 165.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e HUFFMAN
* 198.8 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e FPAQ
* 199.4 kanzi -x64 -b 64m -l 5
* 215.3 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 220.9 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ
* 222.7 kanzi -x64 -b 64m -l 6
* 227.1 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 228.1 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQX
* 228.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e CM
* 232.0 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQX
* 232.4 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ

Here kanzi level 6 gives a 3.3 times smaller result than level 9.
Best kanzi is almost 3.5 times better for size than level 9.

Even the very fast level 4 creates slightly smaller output than level 9.
But again the BWT(S) is the most useful transform here to shrink the thousands of identical lines to a very small size.

## vlog-rnd

First 64 MiB of a calculation log file with very close to randomly ordered lines
(permutations of pair numbers 2 to 20 produced by [shuf -i 2-20](https://www.man7.org/linux/man-pages/man1/shuf.1.html)):
```
$ kanzi -d < v-20p10r-s5-try7-unsorted.64M.knz |(head -5;echo ...;tail -5);echo
17 6 18 12 5 10 16 20 14 8 4 2 15 13 9 11 7 3 19: Qf= 99.17, sd=  2.22, d4=  2.97, Qc= 99.13, s=0.094, Qo= 86.79, P=20, S=4500, N=190, Qf1av= 98.30, Qf1max= 98.65
12 10 19 3 17 13 16 18 2 5 14 20 6 7 15 9 4 11 8: Qf= 99.13, sd=  2.27, d4=  2.92, Qc= 99.09, s=0.096, Qo= 86.34, P=20, S=4500, N=190, Qf1av= 98.25, Qf1max= 98.51
12 8 19 3 7 14 5 10 9 18 17 11 6 15 20 16 13 4 2: Qf= 99.27, sd=  2.08, d4=  2.71, Qc= 99.24, s=0.088, Qo= 85.66, P=20, S=4500, N=190, Qf1av= 98.38, Qf1max= 98.56
17 9 4 7 2 3 15 11 14 12 8 5 13 10 6 20 19 16 18: Qf= 99.11, sd=  2.29, d4=  3.06, Qc= 99.07, s=0.097, Qo= 86.11, P=20, S=4500, N=190, Qf1av= 98.23, Qf1max= 98.43
15 8 3 19 13 20 5 11 2 14 9 4 7 10 6 12 16 18 17: Qf= 99.16, sd=  2.23, d4=  2.79, Qc= 99.12, s=0.094, Qo= 86.34, P=20, S=4500, N=190, Qf1av= 98.27, Qf1max= 98.59
...
15 14 18 13 11 10 4 16 9 8 19 3 5 7 6 12 20 2 17: Qf= 99.14, sd=  2.25, d4=  2.98, Qc= 99.10, s=0.095, Qo= 86.79, P=20, S=4500, N=190, Qf1av= 98.28, Qf1max= 98.71
14 5 13 16 19 18 3 11 9 10 20 6 8 4 15 12 2 7 17: Qf= 99.16, sd=  2.23, d4=  3.01, Qc= 99.12, s=0.094, Qo= 87.25, P=20, S=4500, N=190, Qf1av= 98.25, Qf1max= 98.52
9 6 20 13 18 7 14 3 8 5 11 12 16 17 2 15 19 10 4: Qf= 99.14, sd=  2.25, d4=  2.90, Qc= 99.10, s=0.095, Qo= 87.02, P=20, S=4500, N=190, Qf1av= 98.27, Qf1max= 98.77
4 18 7 19 13 11 6 2 20 17 14 10 12 15 3 8 5 16 9: Qf= 99.24, sd=  2.12, d4=  2.80, Qc= 99.21, s=0.089, Qo= 87.25, P=20, S=4500, N=190, Qf1av= 98.37, Qf1max= 98.76
13 9 15 3 16 14 12 5 4 19 6 20 7 17 8 18 10 2 11: Qf= 99.20, sd=  2.18, d4=  2.85, Qc= 99.16, s=0.092, Qo= 85.44, P=20, S=4500, N=190,
```
The log file is similar to [vlog-top](#vlog-top) and [vlog-mid](#vlog-mid) except for the very important difference that this one is *not* sorted after the end of the calculations (here total qualities after the 5th evening of a repeated 20 pair 10 round bridge tournament with the given permutation for section 5).

Some compression ratios:

*  5.5 kanzi -x64 -b 64m -l 8
*  5.9 kanzi -x64 -b 64m -l 3
*  6.5 gzip -9
*  8.5 kanzi -x64 -b 64m -l 4
*  9.1 zstd --ultra -22
*  9.3 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
*  9.8 kanzi -x64 -b 64m -l 9
* 10.8 bzip2
* 11.4 7za a -m0=ppmd:mem=31:o=32
* 11.8 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQ
* 12.1 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 12.1 kanzi -x64 -b 64m -t PACK -e TPAQX
* 12.1 kanzi -x64 -b 64m -l 5
* 12.2 bzip3
* 12.3 kanzi -x64 -b 64m -l 6
* 12.3 zpaq a ... -m56
* 12.3 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 12.4 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 12.4 bzip3 -b256
* 12.4 zpaq a ... -m46
* 12.5 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 12.6 kanzi -x64 -b 64m -l 7
* 12.6 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ

The compression factor for kanzi level 8 with 64m block size is horribly low as for the sorted [vlog-mid](#vlog-mid) log, and level 9 is worse than both bzip2, level 5 and bzip3.
But here for the unsorted one the BWT(S) is so useful a transformation that the best kanzi combinations beat all tested zpaq presets, including the BWT-focused -m46.

## hcp

The 4.9 MiB file *hcp.html* is a 2-line HTML file.  Line 1 is a small header line.  Line 2 is a large table of bridge handicap ratings, including links in each row.  Small excerpt from the large line 2:
```
[...]<TD><A HREF='klubhac.php?Klubnr=1172'>One-eyed Jacks</A></TD><TD align=center>-1,60</TD></TR><TR class="MasterPointEqualRow"><TD align=center>13</TD><TD><A HREF='LookUpHAC.php[...]
```
Some compression ratios:

*  9.6 gzip -9
* 14.0 zstd --ultra -22
* 15.9 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 17.0 bzip2
* 19.5 bzip3
* 20.4 kanzi -x64 -b 64m -l 6
* 20.6 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 21.3 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 24.0 7za a -m0=ppmd:mem=26:o=22
* 27.0 kanzi -x64 -b 64m -l 9
* 27.3 zpaq a ... -m56
* 27.8 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 27.9 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 27.9 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 28.3 kanzi -x64 -b 64m -t RLT -e TPAQX

## make-g

The 13.7 MiB text file *make-j8_gcc1320.txt* contains 32448 lines of output of a `make -j8` build of gcc 13.2.0 from source.  Most lines are very long.  3 random lines from the file:
```
$ xzcat make-j8_gcc1320.txt.xz | shuf | head -3
/usr/local/src/build/gcc1320/./gcc/xgcc -B/usr/local/src/build/gcc1320/./gcc/ -B/opt/gcc-13.2.0/x86_64-pc-linux-gnu/bin/ -B/opt/gcc-13.2.0/x86_64-pc-linux-gnu/lib/ -isystem /opt/gcc-13.2.0/x86_64-pc-linux-gnu/include -isystem /opt/gcc-13.2.0/x86_64-pc-linux-gnu/sys-include   -fno-checking -O2 -march=skylake -O2  -O2 -march=skylake -DIN_GCC    -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wno-format -Wstrict-prototypes -Wmissing-prototypes -Wold-style-definition  -isystem ./include  -fpic -mlong-double-80 -DUSE_ELF_SYMVER -fcf-protection -mshstk -g -DIN_LIBGCC2 -fbuilding-libgcc -fno-stack-protector  -fpic -mlong-double-80 -DUSE_ELF_SYMVER -fcf-protection -mshstk -I. -I. -I../.././gcc -I../../../../pub/gcc-13.2.0/libgcc -I../../../../pub/gcc-13.2.0/libgcc/. -I../../../../pub/gcc-13.2.0/libgcc/../gcc -I../../../../pub/gcc-13.2.0/libgcc/../include -I../../../../pub/gcc-13.2.0/libgcc/config/libbid -DENABLE_DECIMAL_BID_FORMAT -DHAVE_CC_TLS  -DUSE_TLS  -o _absvsi2_s.o -MT _absvsi2_s.o -MD -MP -MF _absvsi2_s.dep -DSHARED -DL_absvsi2 -c ../../../../pub/gcc-13.2.0/libgcc/libgcc2.c
g++ -std=c++11  -fno-PIE -c  -DTARGET_NAME=\"x86_64-pc-linux-gnu\"  -g -DIN_GCC     -fno-exceptions -fno-rtti -fasynchronous-unwind-tables -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wno-format -Wmissing-format-attribute -Wconditionally-supported -Woverloaded-virtual -pedantic -Wno-long-long -Wno-variadic-macros -Wno-overlength-strings -fno-common  -DHAVE_CONFIG_H -I. -I. -I../../../pub/gcc-13.2.0/gcc -I../../../pub/gcc-13.2.0/gcc/. -I../../../pub/gcc-13.2.0/gcc/../include  -I../../../pub/gcc-13.2.0/gcc/../libcpp/include -I../../../pub/gcc-13.2.0/gcc/../libcody  -I../../../pub/gcc-13.2.0/gcc/../libdecnumber -I../../../pub/gcc-13.2.0/gcc/../libdecnumber/bid -I../libdecnumber -I../../../pub/gcc-13.2.0/gcc/../libbacktrace   -o optinfo-emit-json.o -MT optinfo-emit-json.o -MMD -MP -MF ./.deps/optinfo-emit-json.TPo ../../../pub/gcc-13.2.0/gcc/optinfo-emit-json.cc
depbase=`echo math/ceilq.lo | sed 's|[^/]*$|.deps/&|;s|\.lo$||'`;\
```
Some compression ratios:

*  28.9 gzip -9
*  46.0 bzip2
*  75.8 zstd --ultra -22
*  80.4 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
*  82.3 7za a -m0=ppmd:mem=31:o=32
*  83.0 bzip3
*  94.2 kanzi -x64 -b 64m -l 6
* 106.5 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 109.3 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 117.2 kanzi -x64 -b 64m -l 9
* 129.6 zpaq a ... -m56
* 131.9 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 132.0 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 132.1 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX

## make-w

The 3.3 MiB text file *make-j8_wine_3.3.txt* contains 39407 lines of output of a `make -j8` 32-bit build of [wine-3.3-235-g1c8c9308e7](https://gitlab.winehq.org/wine/wine/-/tree/1c8c9308e74abe5e5d85dfe722dea10e60092e7c) (bleeding edge as of 2018-03-15).  Snippet from inside the file:
```
gcc -m32 -c -o write.o ../../../../git/wine/tools/wmc/write.c -I. -I../../../../git/wine/tools/wmc \
  -I../../include -I../../../../git/wine/include -D__WINESRC__ -Wall -pipe -fno-strict-aliasing \
  -Wdeclaration-after-statement -Wempty-body -Wignored-qualifiers -Wshift-overflow=2 \
  -Wstrict-prototypes -Wtype-limits -Wunused-but-set-parameter -Wvla -Wwrite-strings -Wpointer-arith \
  -Wlogical-op -gdwarf-2 -gstrict-dwarf -fno-omit-frame-pointer -g -O2 -march=core2 -mtune=native -mfpmath=sse
bison -p mcy_ -o mcy.tab.c ../../../../git/wine/tools/wmc/mcy.y
gcc -m32 -c -o config.o ../../../../git/wine/libs/wine/config.c -I. -I../../../../git/wine/libs/wine \
  -I../../include -I../../../../git/wine/include -D__WINESRC__ -DWINE_UNICODE_API="" \
  -DBINDIR='"/opt/wine-3.3-git1/bin"' -DDLLDIR='"/opt/wine-3.3-git1/lib/wine"' -DLIB_TO_BINDIR=\"`../../tools/makedep -R /opt/wine-3.3-git1/lib \
  /opt/wine-3.3-git1/bin`\" -DLIB_TO_DLLDIR=\"`../../tools/makedep -R /opt/wine-3.3-git1/lib /opt/wine-3.3-git1/lib/wine`\" \
  -DBIN_TO_DLLDIR=\"`../../tools/makedep -R /opt/wine-3.3-git1/bin /opt/wine-3.3-git1/lib/wine`\" \
  -DBIN_TO_DATADIR=\"`../../tools/makedep -R /opt/wine-3.3-git1/bin /opt/wine-3.3-git1/share/wine`\" -D_REENTRANT -fPIC -Wall \
  -pipe -fno-strict-aliasing -Wdeclaration-after-statement -Wempty-body -Wignored-qualifiers \
  -Wshift-overflow=2 -Wstrict-prototypes -Wtype-limits -Wunused-but-set-parameter -Wvla \
  -Wwrite-strings -Wpointer-arith -Wlogical-op -gdwarf-2 -gstrict-dwarf -fno-omit-frame-pointer \
  -g -O2 -march=core2 -mtune=native -mfpmath=sse
/usr/local/src/build/wine32/fonts
make[1]: Entering directory '/usr/local/src/build/wine32/fonts'
../tools/sfnt2fon/sfnt2fon -o coue1255.fon ../../../git/wine/fonts/courier.ttf -d 128 13,1255,8
warning: Courier 13: missing glyph for char 05b0
warning: Courier 13: missing glyph for char 05b1
warning: Courier 13: missing glyph for char 05b2
warning: Courier 13: missing glyph for char 05b3
```
Some compression ratios:

* 22.0 gzip -9
* 29.3 zstd --ultra -22
* 29.8 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 33.2 bzip2
* 34.5 bzip3
* 37.9 kanzi -x64 -b 64m -l 6
* 39.3 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 40.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 41.8 7za a -m0=ppmd:mem=26:o=22
* 52.3 kanzi -x64 -b 64m -l 9
* 56.8 zpaq a ... -m56
* 58.9 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 59.0 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 59.0 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX

## wine-trc

The 263.9 MiB text file *wine-bridgecentral_c_wine1.5.0_relay_fpbug_CENSORED_fc16_1.out* contains 4173275 lines of Wine 1.5.0 trace output (`WINEDEBUG=+seh,+relay`) on Fedora 16 Linux with the wine_gecko-1.5-x86 debug libraries to analyze a [floating point bug in Mozilla Gecko 1.4 and 1.5](https://bugs.winehq.org/show_bug.cgi?id=30465).

20 random lines from the file, sorted:
```
$ xzcat wine-bridgecentral_c_wine1.5.0_relay_fpbug_CENSORED_fc16_1.out.xz | shuf | head -20 | sort
0009:Call KERNEL32.MultiByteToWideChar(0000fde9,00000008,01e2a158 "BorderColort\x81\xa1\xe2\x01",0000000b,00000000,00000000) ret=0041c0d7
0009:Call KERNEL32.MultiByteToWideChar(0000fde9,00000008,01fb8898 "Ctl3DlWhite",00000005,00000000,00000000) ret=0041c0d7
0009:Call gdi32.GetPixel(00005e20,000000c8,00000009) ret=0044784e
0009:Call gdi32.GetPixel(0000776c,0000005a,00000002) ret=0044784e
0009:Call gdi32.Rectangle(0000f634,00000000,0000003d,0000035d,0000003f) ret=004472ec
0009:Call gdi32.SetBkMode(0000a3c4,00000002) ret=00447af1
0009:Call msvcrt.realloc(09e503c8,00000010) ret=01c11598
0009:Call ntdll.wine_server_release_fd(000000b8,00000013) ret=7e102bfe
0009:Call user32.GetClientRect(00010250,0032e38c) ret=004c8c78
0009:Ret  KERNEL32.GetLastError() retval=00000000 ret=0040f06d
0009:Ret  gdi32.CreateBrushIndirect() retval=00008f6c ret=00446b1c
0009:Ret  gdi32.GetPixel() retval=00008080 ret=0044784e
0009:Ret  gdi32.GetPixel() retval=00008080 ret=0044784e
0009:Ret  gdi32.GetPixel() retval=00008080 ret=0044784e
0009:Ret  gdi32.GetPixel() retval=00ffffff ret=0044784e
0009:Ret  ntdll.memcmp() retval=00000000 ret=56ef7e8b
0009:Ret  ntdll.wine_server_handle_to_fd() retval=00000000 ret=7e103225
0009:Ret  oleaut32.SysAllocStringLen() retval=00162c7c ret=00406de0
0009:Ret  oleaut32.SysFreeString() retval=00000001 ret=00406ce8
0009:Ret  user32.IsWindowVisible() retval=00000000 ret=004e4e89
```
Some compression ratios:

*  28.1 gzip -9
*  37.6 kanzi -x64 -b 256m -l 9
*  37.6 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
*  37.6 kanzi -x64 -b 256m -t RLT+PACK -e TPAQX
*  50.7 bzip2
*  60.8 7za a -m0=ppmd:mem=31:o=32
*  62.4 kanzi -x64 -b 64m -l 6
*  66.8 bzip3
*  67.9 zstd --ultra -22
*  68.2 bzip3 -b256
*  72.4 kanzi -x64 -b 64m -l 9
*  76.3 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX
*  76.3 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
*  76.5 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
*  79.9 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
*  80.3 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
*  81.0 kanzi -x64 -l 9
*  87.8 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX
*  95.9 zpaq a ... -m56
* 101.1 zpaq a ... -m58
* 105.6 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 110.1 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 110.1 kanzi -x64 -b 64m -t RLT+PACK -e TPAQX
* 116.5 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX

Note that for this file `kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX` is the clear winner
at only 62.2% the size of `kanzi -x64 -b 64m -l 9` -- and that using larger than 32 MiB block size with kanzi level 9
only makes compression worse, more than a factor 2 worse with 256 MiB block size.
Best zpaq compression is about 15% larger than best kanzi for this file.

## gst

Text file *gst-inspect-fc36-1.txt.xz* is a 163523 line (10.7 MiB) GStreamer plugin dump from `gst-inspect-1.0 -a` on Fedora 36 Linux.  Sample snippet:
```
flacparse: Element has no clocking capabilities.
flacparse: Element has no URI handling capabilities.
flacparse:
flacparse: Pads:
flacparse:   SINK: 'sink'
flacparse:     Pad Template: 'sink'
flacparse:   SRC: 'src'
flacparse:     Pad Template: 'src'

flacparse: Element Properties:
flacparse:   check-frame-checksums: Check the overall checksums of every frame
flacparse:                         flags: læselig, som kan skrives
flacparse:                         Boolean. Default: false
flacparse:   disable-passthrough : Force processing (disables passthrough)
flacparse:                         flags: læselig, som kan skrives
flacparse:                         Boolean. Default: false
flacparse:   name                : The name of the object
flacparse:                         flags: læselig, som kan skrives, 0x2000
flacparse:                         String. Default: "flacparse0"
flacparse:   parent              : The parent of the object
flacparse:                         flags: læselig, som kan skrives, 0x2000
flacparse:                         Object of type "GstObject"
mpegaudioparse: Factory Details:
mpegaudioparse:   Rank                     primary + 2 (258)
mpegaudioparse:   Long-name                MPEG1 Audio Parser
mpegaudioparse:   Klass                    Codec/Parser/Audio
```
Some compression ratios:

* 10.7 gzip -9
* 19.3 zstd --ultra -22
* 20.8 bzip2
* 21.2 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 24.4 7za a -m0=ppmd:mem=31:o=32
* 24.7 kanzi -x64 -b 64m -l 6
* 25.5 bzip3
* 30.0 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 32.6 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 40.1 zpaq a ... -m56
* 45.8 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 45.8 kanzi -x64 -b 64m -l 9
* 47.1 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 50.2 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX

## j-fc23

[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) log text for half a year of Fedora 23 Linux usage.  10 random lines from the 98 MiB 926369 line file:
```
$ xzcat journal-CENSORED....txt.xz | shuf -n10 | sed 's/CENSORED/HOSTNAME/g'
aug 24 10:28:06 HOSTNAME cupsd[2230]: argv[4]="1"
nov 06 09:16:34 HOSTNAME /usr/libexec/gdm-x-session[1973]: (II) AIGLX: enabled GLX_SGI_swap_control and GLX_MESA_swap_control
dec 19 09:38:19 HOSTNAME kernel: intel_rapl: RAPL package 0 domain package locked by BIOS
nov 01 16:04:16 HOSTNAME kernel: radeon 0000:01:00.0: fence driver on ring 3 use gpu addr 0x0000000080000c0c and cpu addr 0xffff88024c010c0c
sep 27 15:01:21 HOSTNAME kernel: audit: type=1131 audit(1474981281.170:419): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=vnstat comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
jul 05 15:04:45 HOSTNAME dracut[9251]: -rw-r--r--   1 root     root         4096 Dec 14  2015 usr/lib/kbd/consolefonts/LatArCyrHeb-16.psfu.gz
okt 06 08:43:05 HOSTNAME /usr/libexec/gdm-wayland-session[1252]: Activating service name='org.gtk.vfs.UDisks2VolumeMonitor'
jul 07 09:56:28 HOSTNAME /usr/libexec/gdm-x-session[2078]: (==) intel(0): TearFree disabled
sep 06 07:49:29 HOSTNAME /usr/libexec/gdm-x-session[3732]: "Default Screen Section" for depth/fbbpp 24/32
dec 04 14:09:30 HOSTNAME /usr/libexec/gdm-x-session[1970]: (II) systemd-logind: got resume for 13:67
```
Some compression ratios:

*  8.4 gzip -9
* 12.8 bzip2
* 30.5 zstd --ultra -22
* 32.3 kanzi -x64 -b 64m -l 6
* 32.4 7za a -m0=ppmd:mem=31:o=32
* 35.8 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 39.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 40.6 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 44.0 bzip3 -b256
* 56.7 zpaq a ... -m56
* 58.4 kanzi -x64 -b 64m -l 9
* 58.9 zpaq a ... -m58
* 59.6 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX
* 61.7 kanzi -x64 -b 256m -l 9
* 68.9 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 69.2 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX
* 69.2 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX

## j-fc36

[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) log text for half a year of Fedora 36 Linux usage.  10 random lines from the 33 MiB 291481 line file:
```
$ xzcat journal-CENSORED....txt.xz | shuf -n10 | sed 's/CENSORED/HOSTNAME/g'
apr 21 07:56:01 HOSTNAME audit[1]: SERVICE_STOP pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=initrd-switch-root comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
feb 25 13:28:44 HOSTNAME audit[1]: SERVICE_STOP pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=pmie_farm_check comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
apr 07 11:20:59 HOSTNAME org.gnome.Shell.desktop[3516]: > Warning:          Unsupported maximum keycode 708, clipping.
jan 07 09:43:43 HOSTNAME systemd[1]: Started systemd-udevd.service - Rule-based Manager for Device Events and Files.
maj 10 09:33:24 HOSTNAME audit[2443]: USER_AUTH pid=2443 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:xdm_t:s0-s0:c0.c1023 msg='op=PAM:authentication grantors=pam_permit acct="gdm" exe="/usr/libexec/gdm-session-worker" hostname=HOSTNAME addr=? terminal=/dev/tty1 res=success'
apr 14 10:34:21 HOSTNAME systemd[9378]: Starting dbus-broker.service - D-Bus User Message Bus...
apr 24 17:42:53 HOSTNAME kernel: [drm] add ip block number 4 <smu>
mar 17 22:16:31 HOSTNAME wireplumber[3722]: stopped by signal: Termineret
maj 26 10:20:02 HOSTNAME kernel: pci 0000:00:02.1: enabling Extended Tags
jun 05 17:34:04 HOSTNAME systemd[1]: Stopped target network.target - Network.
```
Some compression ratios (tested 64m and 256m numbers are exactly the same for kanzi for this 33 MiB file):

*  7.7 gzip -9
* 13.0 bzip2
* 30.2 zstd --ultra -22
* 33.8 7za a -m0=ppmd:mem=28:o=14
* 34.8 kanzi -x64 -b 64m -l 6
* 35.8 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 41.3 bzip3 -b256
* 45.1 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 46.5 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 54.9 zpaq a ... -m56
* 57.8 kanzi -x64 -b 64m -l 9
* 59.9 kanzi -x64 -b 64m -t RLT+PACK -e TPAQX
* 60.4 kanzi -x64 -b 64m -t PACK -e TPAQX
* 60.5 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX
* 65.2 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 65.2 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 65.4 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX

## j-191M

[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) log text for a single day of Fedora 41 Linux usage dominated by [systemd-coredump(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-coredump.html) reports of tracker-extract crashing a very large number of times.  10 random lines from the 191 MiB 1683750 line file:
```
$ shuf -n10 j-191M.txt | sed 's/CENSORED/HOSTNAME/g'
                                                 Module libgstcuda-1.0.so.0 from rpm gstreamer1-plugins-bad-free-1.24.10-1.fc41.x86_64
                                                 Module mask0mate.so from rpm frei0r-plugins-2.3.3-4.fc41.x86_64
                                                  Module libgstdvb.so from rpm gstreamer1-plugins-bad-free-1.24.10-1.fc41.x86_64
                                                Module libgstximagesrc.so from rpm gstreamer1-plugins-good-1.24.10-1.fc41.x86_64
                                                 Module libgsteffectv.so from rpm gstreamer1-plugins-good-1.24.10-1.fc41.x86_64
                                                 Module color_only.so from rpm frei0r-plugins-2.3.3-4.fc41.x86_64
                                                 Module libgstsegmentclip.so from rpm gstreamer1-plugins-bad-free-1.24.10-1.fc41.x86_64
                                                 Module libgstmultipart.so from rpm gstreamer1-plugins-good-1.24.10-1.fc41.x86_64
                                                 Module libgstfestival.so from rpm gstreamer1-plugins-bad-free-1.24.10-1.fc41.x86_64
                                                 Module libOpenEXRCore-3_2.so.31 from rpm openexr-3.2.4-3.fc41.x86_64
```
Some compression ratios:

*  11.0 gzip -9
*  49.1 7za a -m0=ppmd:mem=31:o=32
*  63.3 bzip2
* 112.0 kanzi -x64 -b 256m -l 9
* 138.7 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX
* 220.0 zstd --ultra -22
* 225.5 kanzi -x64 -b 64m -l 6
* 248.9 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 259.6 bzip3 -b256
* 272.1 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 273.0 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 294.1 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 318.7 zpaq a ... -m56
* 330.4 zpaq a ... -m58
* 349.8 kanzi -x64 -b 64m -l 9
* 360.5 kanzi -x64 -b 96m -l 9
* 360.6 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 387.0 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 398.0 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 408.5 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX

This is the file used in [Example 2](https://github.com/udickow/kanzi-testing-scripts?tab=readme-ov-file#example-2----interrupted-run-with-explicit-njobs-on-a-191-mib-highly-repetitive-journalctl-log-file).  See comments there.

## j-205M

[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) log text
for 3 months of Fedora 41 Linux usage.
[xsane(1)](http://sane-project.org/sane-frontends.html) dominates the logging with 66% of the 1978634 lines
and 63% of the 204.4 MiB.  10 random lines from the file, slightly masked to conserve privacy:
```
$ shuf -n10 journalctl-HOSTNAME_fc41_... | perl -pe 's/CENSORED/HOSTNAME/g;s/^\S{3}/mmm/'
mmm 15 18:10:51 HOSTNAME xsane[13437]: GFileInfo created without standard::is-backup
mmm 15 18:29:17 HOSTNAME xsane[13437]: file ../gio/gfileinfo.c: line 1654 (g_file_info_get_is_backup): should not be reached
mmm 11 18:22:24 HOSTNAME xsane[18820]: file ../gio/gfileinfo.c: line 1632 (g_file_info_get_is_hidden): should not be reached
mmm 04 17:06:31 HOSTNAME xsane[3485]: GFileInfo created without standard::is-backup
mmm 15 08:26:55 HOSTNAME kernel: integrity: Loading X.509 certificate: UEFI:db
mmm 16 13:45:32 HOSTNAME kernel: CPU topo: Num. threads per package:   6
mmm 15 18:37:16 HOSTNAME xsane[13437]: GFileInfo created without standard::is-hidden
mmm 15 18:02:54 HOSTNAME xsane[13437]: GFileInfo created without standard::is-backup
mmm 22 15:03:11 HOSTNAME xsane[4622]: file ../gio/gfileinfo.c: line 1654 (g_file_info_get_is_backup): should not be reached
mmm 16 18:24:54 HOSTNAME systemd[1]: Stopped fstrim.timer - Discard unused filesystem blocks once a week.
```
Some compression ratios:

*   1.7 kanzi -x64 -b 64m -t RLT+TEXT -e NONE
*   2.0 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e NONE
*   2.0 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e NONE
*   4.6 kanzi -x64 -b 64m -l 8
*   4.6 kanzi -x64 -b 64m -t RLT+TEXT -e TPAQ
*  15.0 kanzi -x64 -l 8
*  19.2 gzip -9
*  23.5 kanzi -x64 -b 64m -t LZ -e NONE
*  27.6 kanzi -x64 -b 64m -l 1
*  30.0 bzip2
*  36.9 kanzi -x64 -b 64m -l 2
*  50.4 kanzi -x64 -b 64m -l 3
*  52.1 kanzi -x64 -b 64m -t ROLZ -e NONE
*  55.6 kanzi -x64 -l 9
*  55.8 kanzi -x64 -b 64m -l 9
*  61.2 kanzi -x64 -b 96m -l 9
*  62.6 kanzi -x64 -b 64m -l 4
*  72.2 kanzi -x64 -b 64m -l 5
*  73.3 xz -T1
*  78.3 zstd -19
*  80.0 7za a -m0=ppmd:mem=31:o=32
*  80.8 bzip3
*  83.2 kanzi -x64 -b 256m -l 9
*  87.4 kanzi -x64 -b 64m -l 6
*  88.0 zstd --ultra -22
*  89.5 xz -T1 -e
*  93.7 kanzi -x64 -b 64m -l 7
* 104.0 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 109.3 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 113.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 116.8 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 124.1 bzip3 -b256
* 135.7 zpaq a ... -m56
* 137.2 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQ
* 137.5 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQ
* 147.1 kanzi -x64 -b 256m -t BWT+MTFT+RLT -e TPAQX
* 150.8 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 154.1 zpaq a ... -m58
* 160.4 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX
* 181.9 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 181.9 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 183.2 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX

Note how extremely poorly kanzi level 8 performs for this file, even worse than gzip (and kanzi level 1).

Kanzi level 9 is also far from optimal: With block size 64m it's worse than level 4-7, zstd level 19+
and 1-threaded default xz; with the optimal block size of 256m it's still worse than kanzi level 6-7,
best zstd and xz with option -e.

Adding in the PACK transform, in addition to the RLT and TEXT
[[already part of level 8 and 9|Home]],
fixes the problem (without need of any LZ or BWT variant),
giving compression ratios even better than zpaq for the same choice of block size (64 MiB or 256 MiB).

## j-8M

[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) log text for about 3 and a half days of Fedora 39 Linux usage (first 8 MiB of logging rounded down to a whole number of lines).  10 random lines from the 76334 line file, 38574 of the lines being warnings from [xsane(1)](http://sane-project.org/sane-frontends.html):
```
$ shuf -n10 journal-CENSORED....8M | sed 's/CENSORED/HOSTNAME/g'
apr 04 14:29:42 HOSTNAME xsane[9551]: GFileInfo created without standard::is-hidden
apr 01 16:20:59 HOSTNAME /usr/libexec/gdm-x-session[4256]: (II) modeset(0): Using exact sizes for initial modes
apr 01 09:26:00 HOSTNAME systemd[1]: iscsi-starter.service was skipped because of an unmet condition check (ConditionDirectoryNotEmpty=/var/lib/iscsi/nodes).
apr 02 13:31:40 HOSTNAME /usr/libexec/gdm-x-session[4872]: (II) modeset(0): Not using default mode "1600x900" (bad mode clock/interlace/doublescan)
apr 01 16:20:59 HOSTNAME /usr/libexec/gdm-x-session[4256]: (II) Initializing extension MIT-SHM
apr 04 14:30:10 HOSTNAME xsane[9551]: GFileInfo created without standard::is-backup
apr 03 20:07:49 HOSTNAME /usr/libexec/gdm-x-session[3414]: > Warning:          Could not resolve keysym XF86MarkWaypoint
apr 04 14:30:12 HOSTNAME xsane[9551]: file ../gio/gfileinfo.c: line 1633 (g_file_info_get_is_hidden): should not be reached
apr 04 14:30:10 HOSTNAME xsane[9551]: file ../gio/gfileinfo.c: line 1633 (g_file_info_get_is_hidden): should not be reached
apr 04 14:30:10 HOSTNAME xsane[9551]: GFileInfo created without standard::is-hidden
```
Some compression ratios (64m and 256m numbers are exactly the same for kanzi for this 8 MiB file):

* 13.1 gzip -9
* 20.5 bzip2
* 44.7 kanzi -x64 -b 64m -l 6
* 48.0 zstd --ultra -22
* 48.8 bzip3
* 50.6 7za a -m0=ppmd:mem=28:o=14
* 51.6 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 54.9 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 55.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 68.4 kanzi -x64 -b 64m -l 9
* 70.0 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 70.0 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 70.1 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 73.9 zpaq a ... -m56

## vlog-top

First 8 MiB, rounded down to a whole number of lines, of a 5.1 GiB sorted log file of augmented [vernum -Q](https://pjms.nl/BALANS/README_en.html#vernum) outputs for each possible permutation of the pair numbers 2 to 12 when 12 pairs play the 4th evening of a specific combined bridge tournament.  The file is sorted numerically by Qo-Qf-Qf1av-Qf1max as priority 1-2-3-4 respectively.  This sorting happens to make `xz -e` a lot slower but also allows for better compression (and the sorting is needed anyway to select a winning permutation for further use).  First and last 5 lines of the test file (`7za a -m0=ppmd:mem=26:o=13` was slightly better than best kanzi for this file):
```
$ 7za x -so v-s4a.8M.7z | (head -5;echo ...;tail -5)
7 11 9 4 6 3 10 8 12 5 2: Qf= 98.84, sd=  1.22, d4=  1.56, Qc= 98.77, s=0.112, Qo= 87.27, P=12, S=720, N=66, Qf1av= 96.18, Qf1max= 97.40
7 9 4 6 11 10 12 8 5 3 2: Qf= 98.84, sd=  1.22, d4=  1.56, Qc= 98.77, s=0.112, Qo= 87.27, P=12, S=720, N=66, Qf1av= 96.01, Qf1max= 97.22
7 12 9 4 6 3 10 8 11 5 2: Qf= 98.84, sd=  1.22, d4=  1.56, Qc= 98.77, s=0.112, Qo= 87.27, P=12, S=720, N=66, Qf1av= 96.01, Qf1max= 97.22
7 9 4 11 6 3 12 8 5 10 2: Qf= 98.84, sd=  1.22, d4=  1.56, Qc= 98.77, s=0.112, Qo= 87.27, P=12, S=720, N=66, Qf1av= 95.99, Qf1max= 97.22
7 11 4 9 6 3 10 8 5 12 2: Qf= 98.84, sd=  1.22, d4=  1.56, Qc= 98.77, s=0.112, Qo= 87.27, P=12, S=720, N=66, Qf1av= 95.99, Qf1max= 97.22
...
3 8 11 4 7 12 10 2 6 5 9: Qf= 97.66, sd=  1.71, d4=  2.28, Qc= 97.60, s=0.157, Qo= 87.27, P=12, S=720, N=66, Qf1av= 94.81, Qf1max= 96.69
3 7 8 12 4 9 6 2 5 10 11: Qf= 97.66, sd=  1.71, d4=  2.25, Qc= 97.60, s=0.157, Qo= 87.27, P=12, S=720, N=66, Qf1av= 94.81, Qf1max= 96.69
3 7 8 12 4 5 11 9 6 10 2: Qf= 97.66, sd=  1.71, d4=  2.38, Qc= 97.60, s=0.157, Qo= 87.27, P=12, S=720, N=66, Qf1av= 94.81, Qf1max= 96.69
3 7 11 4 8 9 10 6 12 5 2: Qf= 97.66, sd=  1.71, d4=  2.38, Qc= 97.60, s=0.157, Qo= 87.27, P=12, S=720, N=66, Qf1av= 94.81, Qf1max= 96.69
3 7 11 4 8 12 9 6 10 5 2: Qf= 97.66, sd=  1.71, d4=  2.38, Qc= 97.60, s=0.157, Qo= 87.27, P=12, S=720, N=66, Qf1av= 94.81, Qf1max= 96.69
```
Some compression ratios (64m and 256m numbers are exactly the same for kanzi for this 8 MiB file):

* 15.1 gzip -9
* 20.5 zstd --ultra -22
* 22.8 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 24.6 bzip2
* 27.6 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 27.8 kanzi -x64 -b 64m -l 6
* 28.3 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 30.6 bzip3
* 32.8 kanzi -x64 -b 64m -l 9
* 34.2 kanzi -x64 -b 64m -t PACK+ZRLT+PACK -e TPAQX
* 34.9 7za a -m0=ppmd:mem=28:o=14
* 35.0 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 35.0 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 35.0 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 35.0 kanzi -x64 -b 64m -t PACK -e TPAQX
* 35.1 7za a -m0=ppmd:mem=26:o=13
* 39.5 zpaq a ... -m56

## vlog-mid

Same type of log as the previous one.  Here exactly 32 MiB carved out from near the middle of the 5.1 GiB sorted log file for the 5th evening of the same 6-table combined bridge tournament as for *vlog-top.*  First and last 5 lines of the test file:
```
$ kanzi -d < middle-32M.log.knz | (head -5;echo ...;tail -5;echo)
 2 5 11: Qf= 98.27, sd=  1.87, d4=  2.35, Qc= 98.15, s=0.137, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.73, Qf1max= 96.89
4 3 12 2 8 7 11 10 5 9 6: Qf= 98.27, sd=  1.87, d4=  2.31, Qc= 98.15, s=0.137, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.73, Qf1max= 96.89
4 3 12 11 6 8 2 9 7 5 10: Qf= 98.27, sd=  1.87, d4=  2.31, Qc= 98.15, s=0.137, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.73, Qf1max= 96.89
4 3 12 11 6 10 7 8 9 2 5: Qf= 98.27, sd=  1.87, d4=  2.52, Qc= 98.15, s=0.137, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.73, Qf1max= 96.89
4 3 12 10 8 7 9 11 5 6 2: Qf= 98.27, sd=  1.87, d4=  2.52, Qc= 98.15, s=0.137, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.73, Qf1max= 96.89
...
12 8 7 4 5 11 2 3 6 10 9: Qf= 98.15, sd=  1.94, d4=  2.40, Qc= 98.02, s=0.142, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.93, Qf1max= 97.01
12 8 2 11 4 5 3 9 10 6 7: Qf= 98.15, sd=  1.94, d4=  2.56, Qc= 98.02, s=0.142, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.93, Qf1max= 97.01
12 8 10 4 3 5 7 2 6 11 9: Qf= 98.15, sd=  1.94, d4=  2.56, Qc= 98.02, s=0.142, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.93, Qf1max= 97.01
12 7 3 4 6 10 2 9 5 11 8: Qf= 98.15, sd=  1.94, d4=  2.72, Qc= 98.02, s=0.142, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.93, Qf1max= 97.01
12 7 10 4 8 9 2 11 3 6 5: Qf= 98.15, sd=  1.94, d4=  2.44, Qc= 98.02, s=0.142, Qo= 88.93, P=12, S=900, N=66, Qf1av= 95.93, Qf1max= 97.0
```
Some compression ratios:

* 10.3 kanzi -x64 -b 64m -l 8
* 16.0 gzip -9
* 21.2 zstd --ultra -22
* 23.1 bzip2
* 24.4 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 25.2 kanzi -x64 -b 64m -l 9
* 25.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 25.9 kanzi -x64 -b 64m -l 6
* 26.2 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 29.5 kanzi -x64 -b 64m -l 7
* 29.6 bzip3 -b256
* 33.5 7za a -m0=ppmd:mem=26:o=13
* 33.7 7za a -m0=ppmd:mem=28:o=14
* 34.2 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 34.2 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 34.2 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 34.2 kanzi -x64 -b 64m -t PACK -e TPAQX
* 34.4 kanzi -x64 -b 64m -t PACK+ZRLT+PACK -e TPAQX
* 41.2 zpaq a ... -m56

Here in the middle of the sorted log, the size differences between kanzi level 9, best kanzi and zpaq are much larger than at the start of the sorted log (and best 7za ppmd now a bit larger than best kanzi instead of smaller).

The compression factor for kanzi level 8 is extremely bad for this file, a lot worse than gzip.

The first 32 MiB of the 5.1 GiB sorted log file were attached to [kanzi issue 21](https://github.com/flanglet/kanzi/issues/21).

## regedit

First 64 MiB of a Windows Vista registry dump from 2009 converted to UTF-8.  10 random lines from the test file:
```
$ kanzi -d < regedit-utf8.64M.knz | shuf -n10

[HKEY_LOCAL_MACHINE\COMPONENTS\Winners\x86_microsoft-windows-netplwiz-client_31bf3856ad364e35_none_bba308fb3ee33c83\6.0]
  3d,61,6d,64,36,34,2c,20,76,65,72,73,69,6f,6e,53,63,6f,70,65,3d,4e,6f,6e,53,\
[HKEY_LOCAL_MACHINE\COMPONENTS\DerivedData\VersionedIndex\6.0.6001.18000_0028f81e\ComponentFamilies\wow64_microsoft-windows-m..uxiliarydisplay-cpl_31bf3856ad364e35_none_8acb50074bd31a41\v!6.0.6000.16386]
[HKEY_LOCAL_MACHINE\SOFTWARE\Classes\Wow6432Node\IE.AssocFile.HTM\shell\print]
@="System Clock"
  b6,83,31,8b,d9,e3,e7,43,68,76,ce,89,0f
  00,70,00,73,00,79,00,73,00,2e,00,64,00,6c,00,6c,00,2c,00,2d,00,33,00,39,00,\
[HKEY_LOCAL_MACHINE\SOFTWARE\Classes\CLSID\{B091E540-83E3-11CF-A713-0020AFD79762}]
"c!windowsfoundation_31bf3856ad364e35_6.0.6000.16386_5d21b3fb4c0c1d6d"=hex:
```
Some compression ratios:

* 10.4 gzip -9
* 13.5 bzip2
* 20.2 bzip3 -b256
* 21.3 kanzi -x64 -b 64m -l 6
* 22.0 zstd --ultra -22
* 22.2 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 22.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 23.2 7za a -m0=ppmd:mem=31:o=32
* 24.7 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 30.4 kanzi -x64 -b 256m -l 9
* 30.4 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 30.4 kanzi -x64 -b 64m -l 9
* 30.5 kanzi -x64 -b 64m -t TEXT -e TPAQX
* 30.5 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX
* 30.5 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 31.0 kanzi -x64 -b 64m -t NONE -e TPAQX
* 31.0 kanzi -x64 -b 64m -t RLT -e TPAQX
* 32.3 kanzi -x64 -b 64m -t PACK -e TPAQX
* 32.3 kanzi -x64 -b 256m -t RLT+PACK -e TPAQX
* 32.9 zpaq a ... -m56
* 33.2 zpaq a ... -m58

## size-v05

The 1.7 MiB output of [size-kanzi-algos-etc.sh version 5](https://github.com/udickow/kanzi-testing-scripts/blob/b37887610a766ffdb134784f1dd52134a0442f9e/size-kanzi-algos-etc.sh) on the xwd test file (next file in this list):
```
$ xzcat size-kanzi-algos-etc-v05-xwd_eb_tv2_del1...xz | (head -5;echo ...;tail -5)
lør  4 jan 16:44:05 CET 2025
  3648828 cat
   879348 gzip -9
  1020389 lz4 -12
   774307 zstd -19
...
   513707 kanzi -x64 -b 64m -t MM+EXE+MM -e TPAQ
   756715 kanzi -x64 -b 64m -t MM+EXE+SRT -e TPAQX
   856755 kanzi -x64 -b 64m -t MM+EXE+RANK -e TPAQX
   506375 kanzi -x64 -b 64m -t MM+EXE+MM -e TPAQX
lør  4 jan 17:18:08 CET 2025
```
Some compression ratios:

*  8.7 gzip -9
* 12.3 zstd --ultra -22
* 12.9 bzip2
* 13.4 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 14.4 kanzi -x64 -b 64m -l 6
* 14.5 bzip3
* 15.0 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 15.7 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 18.2 7za a -m0=ppmd:mem=26:o=13
* 20.5 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 20.5 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 20.7 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 22.9 kanzi -x64 -b 64m -l 9
* 22.9 kanzi -x64 -b 64m -t TEXT -e TPAQX
* 23.0 kanzi -x64 -b 64m -t ZRLT -e TPAQX
* 23.1 kanzi -x64 -b 64m -t ZRLT+TEXT+ZRLT -e TPAQX
* 25.2 zpaq a ... -m56

## xwd

[xwd(1)](https://manpages.org/xwd) dump of a web page with a newspaper article containing a mixture of text, photographs and simple graphics.  Censored info due to rude language in the article title:
```
$ ll eb-tv2-del1.xwd
-r--r--r--. 1 ukd ukd 3648828 14 nov  2011 eb-tv2-del1.xwd

$ file eb-tv2-del1.xwd
eb-tv2-del1.xwd: XWD X Window Dump image data, "Ekstra Bladet - Who the CENSORED is TV-2? - Mozilla Firefox", 868x1050x24
```
Some compression ratios:

* 4.1 gzip -9
* 4.7 zstd --ultra -22
* 5.5 bzip2
* 5.6 7za a -m0=ppmd:mem=26:o=22
* 5.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 5.8 kanzi -x64 -b 64m -l 6
* 5.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 6.1 xz -T1 --lzma2=preset=9e,dict=256MiB
* 6.3 bzip3
* 6.8 xz -T1 --delta=dist=4 --lzma2=preset=7e,lc=4
* 7.4 kanzi -x64 -b 64m -l 9
* 7.4 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 7.4 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 7.4 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 7.4 kanzi -x64 -b 64m -t MM+ZRLT -e TPAQX
* 7.4 zpaq a ... -m56

## mail

First 8 MiB of a mail file with mails from the now retired [wine-patches](https://marc.info/?l=wine-patches&r=1&w=2) mailing list.  File type and 10 random lines from the 132010 line text file:
```
$ file mail-winepatches.8M
mail-winepatches.8M: ASCII text, with very long lines (347), with CRLF, LF line terminators

$ shuf -n10 mail-winepatches.8M
Z210aW1lNjQocHRyKSBNU1ZDUlRfX21rZ210aW1lNjQKZGlmZiAtLWdpdCBhL2RsbHMvbXN2Y3I5
YW5nZWQsIDE1IGluc2VydGlvbnMoKykKCmRpZmYgLS1naXQgYS9kbGxzL2dkaXBsdXMvbWV0YWZp
         :dkim-filter:dkim-signature:arc-authentication-results;
	b=iVXz/qIm3pz6qtZMINF5JtinbAqnOT3TwtWOWFyQ3IetiQB4Y9rWHx9x8HEhAKystgNKQEyoJ0rmzdSamZW0MflidNDgGiXjnG5loBIQNybq4x8RmN73k/t77AVvPEiKMHETCTdcY9q48nsgGnnoMLP87wNrnlz9vHMGYkNuWQg=;
        (version=TLS1_2 cipher=ECDHE-RSA-AES128-GCM-SHA256 bits=128/128);
 by winehq.org with esmtp (Exim 4.84_2)
        h=sender:errors-to:content-transfer-encoding:mime-version:reply-to
 running on the system "mail.codeweavers.com",
Ci0tLSBhL2RsbHMvc2FuZS5kcy9zYW5lX2kuaAorKysgYi9kbGxzL3NhbmUuZHMvc2FuZV9pLmgK
aGFuZGxlcik7CisgICAgcmV0ID0gcF9fbWVtaWNtcF9sKE5VTEwsIHMyLCAxLCBOVUxMKTsKKyAg
```
Some compression ratios:

* 3.7 gzip -9
* 4.3 bzip2
* 5.1 kanzi -x64 -b 64m -l 6
* 5.2 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 5.3 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 5.3 zstd --ultra -22
* 5.4 bzip3
* 5.5 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 5.7 7za a -m0=ppmd:mem=28:o=14
* 5.9 kanzi -x64 -b 64m -l 9
* 5.9 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 5.9 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 5.9 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 6.0 kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX
* 6.1 zpaq a ... -m56

## find-cyg

Output from `find * -ls | sort -k11` in the root of a [cygwin](https://cygwin.com/) installation.  First and last 5 lines of the 5287312 byte 44577 line file:
```
$ xzcat find.cygwin.xz | (head -5;echo ...;tail -5)
tir okt  3 13:43:40 CEST 2017
    35172     56 -r-xr-xr-x   2  root     root        53342 sep  7 08:35 Cygwin-Terminal.ico
    35173      1 -r-xr-xr-x   1  root     root           59 sep  7 08:35 Cygwin.bat
    35170    156 -r-xr-xr-x   1  root     root       157097 sep  7 08:35 Cygwin.ico
   185481      1 -r-xr-xr-x   1  root     root           99 mar 14  2017 bin/2to3
...
    35178      8 -r-xr-xr-x   2  root     root         7742 sep 25 13:28 var/log/setup.log.full
     3632      8 -r-xr-xr-x   2  root     root         6372 sep 29 12:46 var/log/xwin/XWin.0.log
     3346      8 -r-xr-xr-x   2  root     root         4414 sep 27 17:28 var/log/xwin/XWin.0.log.old
    35168      0 -r-xr-xr-x   1  root     root            0 sep 25 13:28 var/run/utmp
tir okt  3 13:43:44 CEST 2017
```
Some compression ratios:

*  9.9 gzip -9
* 13.0 zstd --ultra -22
* 13.1 bzip2
* 14.1 bzip3
* 14.1 kanzi -x64 -b 64m -l 6
* 14.7 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 14.9 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 15.1 7za a -m0=ppmd:mem=26:o=13
* 15.2 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 20.1 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 22.7 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 22.8 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 22.9 kanzi -x64 -b 64m -l 9
* 23.3 kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX
* 24.2 zpaq a ... -m56

## find-win

Output from `find * -ls | sort -k11` in the root of a Windows installation mounted in Linux.  10 random lines from the 30.7 MiB 196938 line file:
```
$ xzcat find-ls-sort-sda2-1.txt.xz|shuf -n10
 19345    8 -rwxrwxrwx   1 root     root         5897 Dec  6  2009 Program\ Files\ (x86)/Microsoft\ Office/Options14/1041/OOBEHelp.htm
 29661   12 -rwxrwxrwx   1 root     root        11697 Mar  2  2011 SWSetup/Drivers/MyWLAN3R/Intel/Win7/Docs/NLD/warranty.htm
 37085    0 drwxrwxrwx   1 root     root            0 Nov 21  2010 Windows/assembly/GAC_MSIL/Microsoft.Windows.Diagnosis.Commands.UpdateDiagReport.Resources/1.0.0.0_en_31bf3856ad364e35
120903    4 -rwxrwxrwx   2 root     root         2499 Sep  4 21:19 Windows/winsxs/Manifests/amd64_microsoft-windows-w..ement-adm.resources_31bf3856ad364e35_6.1.7600.16385_fi-fi_fb9e283278afd4c6.manifest
 14371    4 drwxrwxrwx   1 root     root         4096 Sep  4 22:27 Program\ Files\ (x86)/Hewlett-Packard/HP\ Setup/PCUpdatesPillar/tr
 66449   28 -rwxrwxrwx   3 root     root        27648 Nov 21  2010 Windows/winsxs/amd64_prnlx00v.inf.resources_31bf3856ad364e35_6.1.7600.16385_en-us_ad7f69318e9cbdb0/lxkpclui.dll.mui
 66327    4 -rwxrwxrwx   3 root     root         2048 Nov 21  2010 Windows/System32/spool/drivers/x64/3/en-US/CNBBR342.DLL.mui
 12100    4 -rwxrwxrwx   2 root     root         2939 Mar 16  2011 Program\ Files\ (x86)/EasyBits\ For\ Kids/Programs/My\ First\ Browser/MLSW/ezMDMix1_hun.mls
 27396    4 -rwxrwxrwx   1 root     root          889 Dec 14  2010 SWSetup/Drivers/IntelBT/XP/DOCS/ita/doc_files/image003.jpg
 16004   68 -rwxrwxrwx   2 root     root        66616 Feb 11  2011 Program\ Files\ (x86)/Hewlett-Packard/HP\ Support\ Framework/Resources/HPNetworkCheck/HPSAPopupMessaging.dll
```
Some compression ratios:

* 10.4 gzip -9
* 12.5 bzip2
* 15.0 kanzi -x64 -b 64m -l 6
* 15.8 bzip3 -b256
* 15.9 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 16.0 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 16.3 zstd --ultra -22
* 17.1 7za a -m0=ppmd:mem=28:o=14
* 18.3 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 23.8 kanzi -x64 -b 64m -t RLT+TEXT+PACK -e TPAQX
* 25.9 kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX
* 26.1 kanzi -x64 -b 64m -l 9
* 26.2 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 26.2 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 27.2 zpaq a ... -m56

## .wine

99 MiB tar backup of a 32-bit [Wine prefix](https://gitlab.winehq.org/wine/wine/-/wikis/FAQ#can-i-store-the-virtual-windows-installation-somewhere-other-than-wine) with a [BridgeCentral 3.2.0](https://appdb.winehq.org/objectManager.php?sClass=version&iId=36721) installation.  The 10 largest files in the backup:
```
$ tar tvf wine20180906.tar | sort -nk3 | tail
-rw-rw-r-- bridge/bridge  1525760 2017-07-31 22:38 .wine_i/drive_c/windows/Microsoft.NET/Framework/v4.0.30319/mscorlib.dll
-rw-rw-r-- bridge/bridge  1568768 2017-02-15 07:52 .wine_i/drive_c/BC3/icudt30.dll
-rw-rw-r-- bridge/bridge  1691648 2017-07-31 22:38 .wine_i/drive_c/windows/Microsoft.NET/Framework/v1.1.4322/mscorlib.dll
-rw-rw-r-- bridge/bridge  1691648 2017-07-31 22:38 .wine_i/drive_c/windows/Microsoft.NET/Framework/v2.0.50727/mscorlib.dll
-rw-rw-r-- bridge/bridge  1716532 2018-03-18 12:04 .wine_i/drive_c/windows/system32/kernel32.dll
-rwxrwxr-x bridge/bridge  2641408 2017-09-05 17:47 .wine_i/drive_c/BC3/WebUpdate.exe
-rw-rw-r-- bridge/bridge  3846144 2017-02-15 07:57 .wine_i/drive_c/BC3/FBCLIENT.DLL
-rw-rw-r-- bridge/bridge 10485760 2018-09-05 00:06 .wine_i/drive_c/users/bridge/Application Data/wine_gecko/places.sqlite
-rw-rw-r-- bridge/bridge 10653696 2018-08-17 16:16 .wine_i/drive_c/BC3/Data/9999.FDB
-rwxrwxr-x bridge/bridge 45995008 2018-08-27 19:18 .wine_i/drive_c/BC3/BridgeCentral.exe
```
Some compression ratios:

* 2.8 gzip -9
* 3.0 bzip2
* 3.1 kanzi -x64 -b 64m -l 6
* 3.2 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 3.4 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 3.6 bzip3 -b256
* 3.7 7za a -m0=ppmd:mem=31:o=32
* 4.1 zstd --ultra -22
* 4.4 xz -T1 --lzma2=preset=9e,dict=256MiB
* 4.7 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 4.7 kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX
* 4.7 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 4.8 kanzi -x64 -b 64m -l 9
* 4.9 kanzi -x64 -b 256m -l 9
* 5.1 zpaq a ... -m58

## Median

The median of the 30 values for the given algorithm, i.e. the mean of number 15 and 16 in sorted order.

Some medians of compression ratios:

*  9.7 gzip -9
* 13.0 bzip2
* 16.0 lrzip -p1
* 17.8 zstd --ultra -22
* 18.1 lrzip -zp1
* 18.6 bzip3
* 19.7 xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB
* 19.8 bzip3 -b256
* 20.8 kanzi -x64 -b 64m -l 6
* 21.6 kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ
* 21.7 kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX
* 21.7 kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ
* 22.2 kanzi -x64 -b 64m -t BWT+LZP -e TPAQ
* 23.4 7za a -m0=ppmd:mem=31:o=32
* 24.9 zpaq a ... -m46
* 26.5 kanzi -x64 -b 256m -l 9
* 26.5 kanzi -x64 -b 64m -l 9
* 26.7 kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX
* 26.8 kanzi -x64 -b 64m -t MM+ZRLT -e TPAQX
* 27.0 kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX
* 27.2 kanzi -x64 -b 64m -t RLT -e TPAQX
* 29.1 kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX
* 29.2 kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX
* 29.2 kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX
* 29.2 kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX
* 29.5 kanzi -x64 -b 64m -t PACK+ZRLT+PACK -e TPAQX
* 29.5 kanzi -x64 -b 64m -t PACK -e TPAQX
* 29.6 kanzi -x64 -b 256m -t RLT+PACK -e TPAQX
* 30.1 zpaq a ... -m56
* 30.3 zpaq a ... -m58
