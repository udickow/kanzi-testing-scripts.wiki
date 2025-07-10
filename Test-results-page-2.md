### Legend

- ***Best*** compression
-  **2nd best** compression unless kanzi was best
-   *3rd best* compression if kanzi was neither best nor 2nd best
- Median: median of all 29 test file values (14 values are <= median, the other 14 are >= median)

# Sizes relative to “kanzi -x64 -b 64m -l 9” for 2nd page of test input files, and median of all 29

| Compressor                                           |     bashref |     spilres |      boot39 |      boot30 |      Median |
| ---------------------------------------------------- | ----------: | ----------: | ----------: | ----------: | ----------: |
|                                                      |        HTML |        HTML |        Text |        Text |     Various |
| cat                                                  |    8.715    |   52.667    |  170.836    |   67.091    |   26.989    |
| xz -T1 --delta=dist=4 --lzma2=preset=7e,lc=4         |    2.407    |    1.490    |    0.856    |    0.733    |    2.101    |
| gzip -9                                              |    1.756    |    2.890    |    7.951    |    1.747    |    2.372    |
| bzip2                                                |    1.224    |    1.062    |    2.035    |    0.852    |    1.592    |
| zstd --ultra -22                                     |    1.395    |    1.247    |    0.753    |    0.710    |    1.395    |
| lrzip -p1                                            |    1.449    |    1.645    |    0.918    |    1.147    |    1.445    |
| xz -T1 --lzma2=preset=9e,dict=256MiB                 |    1.362    |    1.148    |    0.735    |    0.706    |    1.266    |
| xz -T1 --lzma2=preset=9e,lc=4,pb=0,dict=256MiB       |    1.358    |    1.141    |    0.732    |    0.705    |    1.261    |
| kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX           |    1.212    |    0.780    | ***0.411*** |    0.312    |    1.222    |
| kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ           |    1.205    | ***0.774*** |    0.415    |    0.295    |    1.227    |
| 7za a -m0=ppmd:mem=26:o=22                           |    1.131    |    1.333    |    2.377    |    1.037    |    1.318    |
| 7za a -m0=ppmd:mem=26:o=13                           |    1.069    |    1.544    |    3.749    |    1.166    |    1.324    |
| kanzi -x64 -b 64m -l 6                               |    1.154    |    0.885    |    0.528    |    0.301    |    1.244    |
| kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ      |    1.138    |    0.826    |    0.485    | ***0.289*** |    1.168    |
| 7za a -m0=ppmd:mem=31:o=32                           |    1.146    |    1.117    |    1.871    |    0.929    |    1.277    |
| bzip3                                                |    1.151    |    1.085    |    0.854    |    0.628    |    1.164    |
| bzip3 -b256                                          |    1.151    |    1.085    |    0.854    |    0.567    |    1.170    |
| 7za a -m0=ppmd:mem=28:o=14                           |    1.067    |    1.514    |    3.574    |    1.129    |    1.321    |
| lrzip -zp1                                           |    1.200    |    1.497    |    0.890    |    1.020    |    1.251    |
| kanzi -x64 -b 64m -t PACK+ZRLT+PACK -e TPAQX         |    1.095    |    0.983    |    0.723    |    0.681    |    1.005    |
| kanzi -x64 -b 64m -t PACK -e TPAQX                   |    1.095    |    0.981    |    0.731    |    0.707    |    1.003    |
| zpaq a ... -m46                                      |    1.045    |    1.140    |    0.653    |    1.345    |    1.110    |
| kanzi -x64 -b 256m -t RLT+PACK -e TPAQX              |    1.095    |    0.913    |    0.726    |    0.677    |    1.000    |
| kanzi -x64 -b 64m -t ZRLT+TEXT+ZRLT -e TPAQX         |    1.037    |    1.017    |    1.104    |    1.035    |    1.036    |
| kanzi -x64 -b 64m -t MM+ZRLT -e TPAQX                |    1.024    |    1.018    |    1.095    |    1.094    |    1.021    |
| kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX               |    1.025    |    1.008    |    1.082    |    1.088    |    1.006    |
| kanzi -x64 -b 64m -t RLT -e TPAQX                    |    1.025    |    1.000    |    1.076    |    1.085    |    1.000    |
| kanzi -x64 -b 64m -t TEXT -e TPAQX                   |  **0.997**  |    1.023    |    1.007    |    1.002    |    1.003    |
| kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX          |    1.040    |    0.888    |    0.675    |    0.636    |    0.991    |
| kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX          |    1.039    |    0.876    |    0.678    |    0.637    |    0.976    |
| kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX |    1.054    |    1.017    |    0.891    |    0.872    |    1.010    |
| kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX         |    1.040    |    0.888    |    0.675    |    0.640    |    0.977    |
| kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX         |    1.039    |    0.876    |    0.678    |    0.643    |  **0.975**  |
| kanzi -x64 -b 64m -l 9                               |    1.000    |    1.000    |    1.000    |    1.000    |    1.000    |
| kanzi -x64 -b 96m -l 9                               |    1.000    |    1.000    |    1.000    |    1.000    |    1.000    |
| kanzi -x64 -b 256m -l 9                              |    1.000    |    1.000    |    1.000    |    1.001    |    1.000    |
| kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX         |    1.040    |    0.913    |    0.675    |    0.641    |    1.000    |
| zpaq a ... -m56                                      | ***0.982*** |    0.963    |    0.970    |    0.867    | ***0.963*** |
| zpaq a ... -m58                                      | ***0.982*** |    0.963    |    0.970    |    0.867    | ***0.963*** |

# Sizes in bytes for test input files, page 2 of 5

| Compressor                                           |      bashref |      spilres |       boot39 |       boot30 |
| ---------------------------------------------------- | -----------: | -----------: | -----------: | -----------: |
|                                                      |         HTML |         HTML |         Text |         Text |
| cat                                                  |    866233    |   1074558    |   6299562    |  25260210    |
| xz --delta=dist=4 --lzma2=preset=7e,lc=4             |    239200    |     30392    |     31548    |    275804    |
| gzip -9                                              |    174568    |     58957    |    293177    |    657847    |
| bzip2                                                |    121650    |     21669    |     75041    |    320881    |
| zstd --ultra -22                                     |    138622    |     25434    |     27758    |    267177    |
| lrzip -p1                                            |    144041    |     33555    |     33854    |    431952    |
| xz --lzma2=preset=9e,dict=256MiB                     |    135340    |     23428    |     27096    |    265708    |
| xz --lzma2=preset=9e,lc=4,pb=0,dict=256MiB           |    134932    |     23272    |     26996    |    265252    |
| kanzi -x64 -b 64m -t BWT+MTFT+RLT -e TPAQX           |    120451    |     15920    |  ***15172*** |    117344    |
| kanzi -x64 -b 64m -t BWTS+MTFT+RLT -e TPAQ           |    119807    |  ***15784*** |     15312    |    111223    |
| 7za a -m0=ppmd:mem=26:o=22                           |    112464    |     27202    |     87649    |    390462    |
| 7za a -m0=ppmd:mem=26:o=13                           |    106266    |     31500    |    138234    |    438983    |
| kanzi -x64 -b 64m -l 6                               |    114748    |     18066    |     19486    |    113436    |
| kanzi -x64 -b 64m -t TEXT+BWTS+SRT+ZRLT -e TPAQ      |    113119    |     16857    |     17889    | ***108691*** |
| 7za a -m0=ppmd:mem=31:o=32                           |    113924    |     22789    |     69002    |    349726    |
| bzip3                                                |    114433    |     22146    |     31486    |    236500    |
| bzip3 -b256                                          |    114433    |     22146    |     31486    |    213465    |
| 7za a -m0=ppmd:mem=28:o=14                           |    106088    |     30892    |    131807    |    424964    |
| lrzip -zp1                                           |    119253    |     30549    |     32836    |    383972    |
| kanzi -x64 -b 64m -t PACK+ZRLT+PACK -e TPAQX         |    108803    |     20054    |     26670    |    256387    |
| kanzi -x64 -b 64m -t PACK -e TPAQX                   |    108803    |     20006    |     26966    |    266139    |
| zpaq a ... -m46                                      |    103854    |     23263    |     24067    |    506265    |
| kanzi -x64 -b 256m -t RLT+PACK -e TPAQX              |    108835    |     18638    |     26766    |    254819    |
| kanzi -x64 -b 64m -t ZRLT+TEXT+ZRLT -e TPAQX         |    103103    |     20746    |     40706    |    389812    |
| kanzi -x64 -b 64m -t MM+ZRLT -e TPAQX                |    101803    |     20766    |     40366    |    412012    |
| kanzi -x64 -b 64m -t ZRLT+RLT -e TPAQX               |    101895    |     20558    |     39882    |    409472    |
| kanzi -x64 -b 64m -t RLT -e TPAQX                    |    101883    |     20402    |     39666    |    408504    |
| kanzi -x64 -b 64m -t TEXT -e TPAQX                   |   **99135**  |     20882    |     37130    |    377104    |
| kanzi -x64 -b 64m -t TEXT+PACK+RLT -e TPAQX          |    103395    |     18122    |     24878    |    239523    |
| kanzi -x64 -b 64m -t TEXT+RLT+PACK -e TPAQX          |    103255    |     17874    |     24994    |    239763    |
| kanzi -x64 -b 256m -t TEXT+RLT+LZP+PACK+RLT -e TPAQX |    104756    |     20751    |     32871    |    328180    |
| kanzi -x64 -b 256m -t TEXT+PACK+RLT -e TPAQX         |    103395    |     18122    |     24878    |    241067    |
| kanzi -x64 -b 256m -t TEXT+RLT+PACK -e TPAQX         |    103255    |     17874    |     24994    |    242267    |
| kanzi -x64 -b 64m -l 9                               |     99396    |     20403    |     36875    |    376509    |
| kanzi -x64 -b 96m -l 9                               |     99396    |     20403    |     36875    |    376509    |
| kanzi -x64 -b 256m -l 9                              |     99396    |     20403    |     36875    |    376729    |
| kanzi -x64 -b 256m -t RLT+TEXT+PACK -e TPAQX         |    103411    |     18638    |     24906    |    241491    |
| zpaq a ... -m56                                      |  ***97567*** |     19654    |     35773    |    326246    |
| zpaq a ... -m58                                      |  ***97567*** |     19654    |     35773    |    326246    |
