Welcome to the kanzi-testing-scripts wiki!

Initially it contains test results using
[kanzi-cpp](https://github.com/flanglet/kanzi-cpp) 2.3.0-176-g5cef3ce8
([git 2024-12-07](https://github.com/flanglet/kanzi-cpp/commit/5cef3ce89737db9fe2060004d551366df8fed346)),
lrzip 0.631 and mostly bzip3 1.4.0.r7-ge57ae08 and Fedora 36 Linux standard builds of the other compression
programs used by the testing script, e.g. zstd 1.5.5.

The exception is that the 4 most recently added test files (boot39, boot30, j-205M and vlog-rnd) were tested with Fedora 42 Linux
standard builds of bzip3, zstd etc., e.g. bzip3 1.5.2 and zstd 1.5.7, plus a much newer kanzi for the vlog-rnd file (kanzi 2.5.1).
For bzip3 the difference is only a few bytes but for zstd some files are 1.5-2% smaller with zstd 1.5.7 than with 1.5.5.

In this December 2024 snapshot of kanzi-cpp, the preset levels 1-9 were
[defined](https://github.com/flanglet/kanzi-cpp/blob/5cef3ce89737db9fe2060004d551366df8fed346/src/app/Kanzi.cpp#L122)
this way:
```
        0 = NONE&NONE (store)
        1 = PACK+LZ&NONE
        2 = DNA+LZ&HUFFMAN
        3 = TEXT+UTF+PACK+MM+LZX&HUFFMAN
        4 = TEXT+UTF+EXE+PACK+MM+ROLZ&NONE
        5 = TEXT+UTF+BWT+RANK+ZRLT&ANS0
        6 = TEXT+UTF+BWT+SRT+ZRLT&FPAQ
        7 = LZP+TEXT+UTF+BWT+LZP&CM
        8 = EXE+RLT+TEXT+UTF+DNA&TPAQ
        9 = EXE+RLT+TEXT+UTF+DNA&TPAQX
```
On some highly repetitive text files, kanzi level 8 and 9 perform very poorly for some or all tested block sizes (64 and 256 MiB mainly,
plus defaults 32 MiB for level 9 and 16 MiB for level 8).

The table below highlights this via an excerpt of rows and columns from the *Test results page 1-5* pages (right pane)
of compressed sizes relative to the kanzi level 9 size (with 64 MiB block size) for the given test file.

The combination TEXT+RLT+PACK&TPAQX was chosen as a good all-round alternative to level 9
because it is the most stable one among all test files and 64m-vs-256m block sizes.
It also has the lowest median relative size among the 30 test files (97.2% of kanzi -b 64m -l 9).

The worst case for this combination relative to kanzi level 9 is for the rather small
[[size-v05|Test-file-descriptions#size-v05]] (3.5 MiB) file,
giving a 11.8% larger compressed size than kanzi level 9.

The 2nd worst case among the 30 test files is for [[bashref|Test-file-descriptions#bashref]] (846 KiB) with TEXT+RLT+PACK&TPAQX
being 4% larger than level 9.
(Actually 4-4.5% worse for equal block size for [[.wine|Test-file-descriptions#wine]] (99 MiB) but you get back at
0-1 byte difference if using EXE+TEXT+RLT+PACK&TPAQX as level 9 replacement, and this added EXE doesn't
disturb the other size improvements for this combination at all).

The current definition of level 9 performs with much less stability among the 30 test files.

For the files [[j-191M|Test-file-descriptions#j-191m]] (191 MiB) and [[wine-trc|Test-file-descriptions#wine-trc]] (264 MiB)
block size 256m makes level 9 generate 3.1 and 1.9 times larger output than block size 64m, as we see in the table below.

For the files [[j-205M|Test-file-descriptions#j-205m]] (204.4 MiB) and [[boot30|Test-file-descriptions#boot30]] (24 MiB)
both block size 256m and 64m give much worse results for level 9 than for TEXT+RLT+PACK&TPAQX, although for the latter
it's by far even better to use level 6 or a custom BWT(S) combination with TPAQ(X).

Note that in the table below the legend is differently defined than in the detailed results pages.  Here it is:

- ***Best*** compression in this column, disregarding zpaq
-  **2nd best** compression in this column, disregarding zpaq
-   *unusually bad* compression for *this* compressor relative to 64m kanzi level 9

| Compressor                                           |      j-205M |      boot30 |    wine-trc |      j-191M |    size-v05 |  Median(30) |
| ---------------------------------------------------- | ----------: | ----------: | ----------: | ----------: | ----------: | ----------: |
| cat                                                  |   55.782    |   67.091    |   72.436    |  349.805    |   22.918    |   26.545    |
| kanzi -x64 -b 64m -l 9                               |    1.000    |    1.000    |    1.000    |    1.000    | ***1.000*** |    1.000    |
| kanzi -x64 -b 256m -l 9                              |    0.670    |    1.001    |   *1.925*   |   *3.124*   | ***1.000*** |    1.000    |
| kanzi -x64 -b 64m -l 6                               |    0.638    | ***0.301*** |    1.162    |    1.551    |    1.589    |    1.214    |
| xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB       |    0.536    |    0.705    |    0.907    |    1.406    |    1.713    |    1.253    |
| bzip3 -b256                                          |    0.449    |    0.567    |    1.062    |    1.347    |    1.584    |    1.167    |
| kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX          |  **0.370**  |  **0.637**  | ***0.622*** |  **0.970**  |   *1.118*   |  **0.973**  |
| zpaq a ... -m58                                      |    0.362    |    0.867    |    0.716    |    1.059    |    0.910    |    0.962    |
| kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX         | ***0.307*** |    0.643    |  **0.949**  | ***0.879*** |   *1.118*   | ***0.972*** |
