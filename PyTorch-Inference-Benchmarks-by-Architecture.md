All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

PSNR and SSIM scores are a rough measure of quality, higher is better. These scores should not be taken as an absolute that one architecture is better than another. Metrics are calculated using the officially released models optimized on L1 loss, and most are trained on the DF2K training dataset. PSNR and SSIM are calculated on the Y channel of the Urban100 validation dataset, one of the standard research validation sets. 

## By Scale

### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  4x              |  558.14|  0.0018|    0.23 GB|    52,968|-|-|
|ultracompact  4x                   |  141.02|  0.0071|    0.27 GB|   325,488|-|-|
|spanplus_sts  4x                   |  138.89|  0.0072|    0.49 GB|   693,160|-|-|
|compact  4x                        |   78.28|  0.0128|    0.27 GB|   621,424|-|-|
|spanplus_s  4x                     |   67.60|  0.0148|    1.09 GB|   687,707|-|-|
|spanplus_st  4x                    |   60.49|  0.0165|    0.68 GB| 2,236,728|-|-|
|span  4x                           |   60.23|  0.0166|    1.23 GB| 2,236,728|26.18|0.7879|
|spanplus  4x                       |   40.42|  0.0247|    1.43 GB| 2,228,507|-|-|
|mosr_t  4x                         |   38.02|  0.0263|    0.70 GB|   609,888|-|-|
|realcugan  4x                      |   26.79|  0.0373|    1.93 GB| 1,406,812|-|-|
|lmlt_tiny  4x                      |   20.25|  0.0494|    0.54 GB|   251,040|26.08|0.7838|
|artcnn  4x                         |   12.44|  0.0804|    0.69 GB| 3,864,048|-|-|
|lmlt_base  4x                      |   11.77|  0.0849|    0.72 GB|   671,808|26.44|0.7949|
|plksr_tiny  4x                     |    9.31|  0.1074|    0.50 GB| 2,370,544|26.34|0.7942|
|lmlt_large  4x                     |    8.36|  0.1196|    0.95 GB| 1,295,328|26.63|0.8001|
|mosr  4x                           |    6.58|  0.1519|    0.91 GB| 4,287,600|-|-|
|esrgan_lite  4x                    |    6.00|  0.1668|    1.31 GB| 5,021,155|-|-|
|scunet_aaf6aa  4x                  |    5.65|  0.1770|    3.58 GB|15,207,468|-|-|
|eimn_a  4x                         |    5.16|  0.1936|    1.59 GB|   880,870|26.68|0.8027|
|omnisr  4x                         |    4.88|  0.2049|    1.45 GB|   805,376|26.95|0.8105|
|eimn_l  4x                         |    4.51|  0.2216|    1.59 GB| 1,002,496|26.88|0.8084|
|hit_sir  4x                        |    3.13|  0.3190|    2.08 GB|   791,540|26.71|0.8045|
|hit_sng  4x                        |    2.63|  0.3808|    2.08 GB| 1,032,060|26.75|0.8053|
|plksr  4x                          |    2.58|  0.3879|    0.52 GB| 7,386,096|26.85|0.8097|
|hit_srf  4x                        |    2.56|  0.3913|    2.08 GB|   866,420|26.8|0.8069|
|realplksr pixelshuffle true 4x     |    2.35|  0.4254|    0.59 GB| 7,389,680|-|-|
|realplksr pixelshuffle false 4x    |    2.35|  0.4255|    0.59 GB| 7,389,680|-|-|
|realplksr dysample true 4x         |    2.31|  0.4332|    1.43 GB| 7,402,243|-|-|
|realplksr dysample false 4x        |    2.30|  0.4346|    1.43 GB| 7,402,243|-|-|
|esrgan  4x                         |    1.86|  0.5365|    2.53 GB|16,697,987|27.03|0.8153|
|atd_light  4x                      |    1.09|  0.9208|    3.72 GB|   768,792|26.97|0.8107|
|swinir_s  4x                       |    1.08|  0.9283|    1.78 GB|   929,628|26.47|0.798|
|srformer_light  4x                 |    1.06|  0.9473|    1.61 GB|   872,748|26.67|0.8032|
|swinir_m  4x                       |    0.69|  1.4465|    3.19 GB|11,900,199|27.45|0.8254|
|dat_light  4x                      |    0.61|  1.6336|    3.11 GB|   572,766|26.64|0.8033|
|hat_s  4x                          |    0.50|  2.0021|   10.92 GB| 9,621,183|27.87|0.8346|
|dat_s  4x                          |    0.45|  2.2064|    3.91 GB|11,212,131|27.68|0.83|
|hat_m  4x                          |    0.44|  2.2659|   11.60 GB|20,772,507|27.97|0.8368|
|swinir_l  4x                       |    0.41|  2.4141|    4.25 GB|28,013,059|-|-|
|srformer  4x                       |    0.28|  3.5163|    3.95 GB|10,543,503|27.68|0.8311|
|dat_2  4x                          |    0.28|  3.5858|    4.98 GB|11,212,131|27.86|0.8341|
|dat  4x                            |    0.28|  3.5956|    5.00 GB|14,802,051|27.87|0.8343|
|atd  4x                            |    0.27|  3.6436|    7.94 GB|20,260,929|28.22|0.8414|
|rgt_s  4x                          |    0.27|  3.6629|   17.66 GB|10,198,767|27.89|0.8347|
|hat_l  4x                          |    0.23|  4.3651|   11.67 GB|40,846,575|28.6|0.8498|
|rgt  4x                            |    0.21|  4.8629|   17.70 GB|13,365,543|27.98|0.8369|
|drct  4x                           |    0.18|  5.4291|    7.10 GB|14,139,579|28.06|0.8378|
|drct_l  4x                         |    0.09| 10.8363|    7.21 GB|27,580,719|28.7|0.8508|
|drct_xl  4x                        |    0.08| 12.6152|    7.25 GB|32,061,099|-|-|
|tscunet  4x                        |-       |-       |-       |-         |-|-|

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  3x              |  736.65|  0.0014|    0.14 GB|    48,411|-|-|
|ultracompact  3x                   |  152.16|  0.0066|    0.22 GB|   313,371|-|-|
|spanplus_sts  3x                   |  147.29|  0.0068|    0.44 GB|   687,091|-|-|
|spanplus_s  3x                     |   87.90|  0.0114|    0.64 GB|   684,067|-|-|
|compact  3x                        |   81.34|  0.0123|    0.22 GB|   609,307|-|-|
|spanplus_st  3x                    |   60.70|  0.0165|    0.63 GB| 2,227,635|-|-|
|span  3x                           |   60.66|  0.0165|    1.19 GB| 2,227,635|-|-|
|spanplus  3x                       |   47.70|  0.0210|    0.81 GB| 2,223,075|-|-|
|mosr_t  3x                         |   38.60|  0.0259|    0.65 GB|   600,795|-|-|
|lmlt_tiny  3x                      |   20.45|  0.0489|    0.49 GB|   244,215|28.1|0.8503|
|realcugan  3x                      |   16.37|  0.0611|    3.43 GB| 1,286,326|-|-|
|artcnn  3x                         |   12.48|  0.0801|    0.64 GB| 3,845,883|-|-|
|lmlt_base  3x                      |   11.79|  0.0848|    0.67 GB|   660,447|28.48|0.8581|
|plksr_tiny  3x                     |    9.33|  0.1072|    0.45 GB| 2,358,427|28.51|0.8599|
|lmlt_large  3x                     |    8.39|  0.1192|    0.90 GB| 1,279,431|28.72|0.8628|
|mosr  3x                           |    6.61|  0.1513|    0.86 GB| 4,275,483|-|-|
|esrgan_lite  3x                    |    6.30|  0.1586|    0.79 GB| 5,011,907|-|-|
|eimn_a  3x                         |    5.16|  0.1937|    1.54 GB|   868,753|28.87|0.866|
|omnisr  3x                         |    4.88|  0.2051|    1.40 GB|   793,259|29.12|0.8712|
|eimn_l  3x                         |    4.53|  0.2207|    1.54 GB|   990,379|29.05|0.8698|
|hit_sir  3x                        |    3.14|  0.3186|    2.03 GB|   780,179|28.93|0.8673|
|hit_sng  3x                        |    2.62|  0.3810|    2.03 GB| 1,020,699|28.91|0.8671|
|plksr  3x                          |    2.57|  0.3889|    0.47 GB| 7,373,979|29.1|0.8713|
|hit_srf  3x                        |    2.56|  0.3907|    2.03 GB|   855,059|28.99|0.8687|
|realplksr pixelshuffle false 3x    |    2.35|  0.4249|    0.54 GB| 7,377,563|-|-|
|realplksr pixelshuffle true 3x     |    2.35|  0.4259|    0.54 GB| 7,377,563|-|-|
|realplksr dysample true 3x         |    2.34|  0.4280|    0.56 GB| 7,380,617|-|-|
|realplksr dysample false 3x        |    2.33|  0.4290|    0.56 GB| 7,380,617|-|-|
|esrgan  3x                         |    1.92|  0.5196|    1.46 GB|16,661,059|-|-|
|atd_light  3x                      |    1.08|  0.9241|    3.67 GB|   759,699|29.17|0.8709|
|swinir_s  3x                       |    1.07|  0.9356|    1.73 GB|   918,267|28.66|0.8624|
|srformer_light  3x                 |    1.06|  0.9472|    1.56 GB|   861,387|28.81|0.8655|
|swinir_m  3x                       |    0.70|  1.4351|    3.12 GB|11,937,127|29.75|0.8826|
|dat_light  3x                      |    0.62|  1.6182|    3.06 GB|   561,405|28.89|0.8666|
|hat_s  3x                          |    0.51|  1.9798|   10.87 GB| 9,658,111|30.15|0.8879|
|dat_s  3x                          |    0.45|  2.2032|    3.87 GB|11,249,059|29.98|0.8846|
|hat_m  3x                          |    0.44|  2.2477|   11.55 GB|20,809,435|30.23|0.8896|
|srformer  3x                       |    0.28|  3.5288|    3.90 GB|10,580,431|30.04|0.8865|
|dat_2  3x                          |    0.28|  3.5789|    4.93 GB|11,249,059|30.13|0.8878|
|dat  3x                            |    0.28|  3.6080|    4.95 GB|14,838,979|30.18|0.8886|
|atd  3x                            |    0.28|  3.6347|    7.98 GB|20,297,857|30.52|0.8924|
|rgt_s  3x                          |    0.27|  3.6497|   17.61 GB|10,235,695|30.18|0.8884|
|hat_l  3x                          |    0.23|  4.3383|   11.63 GB|40,883,503|30.92|0.8981|
|rgt  3x                            |    0.21|  4.7731|   17.65 GB|13,402,471|30.28|0.8899|
|drct  3x                           |    0.18|  5.4090|    7.05 GB|14,176,507|30.34|0.891|
|drct_l  3x                         |    0.09| 10.8254|    7.16 GB|27,617,647|31.14|0.9004|
|drct_xl  3x                        |    0.08| 12.6369|    7.20 GB|32,098,027|-|-|
|swinir_l  3x                       |-       |-       |-       |-         |-|-|
|scunet_aaf6aa  3x                  |-       |-       |-       |-         |-|-|
|tscunet  3x                        |-       |-       |-       |-         |-|-|

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  2x              |  788.85|  0.0013|    0.09 GB|    45,156|-|-|
|ultracompact  2x                   |  155.81|  0.0064|    0.19 GB|   304,716|-|-|
|spanplus_sts  2x                   |  149.64|  0.0067|    0.41 GB|   682,756|-|-|
|spanplus_s  2x                     |  117.45|  0.0085|    0.41 GB|   681,467|-|-|
|compact  2x                        |   82.72|  0.0121|    0.19 GB|   600,652|-|-|
|spanplus_st  2x                    |   61.55|  0.0162|    0.60 GB| 2,221,140|-|-|
|span  2x                           |   60.95|  0.0164|    1.15 GB| 2,221,140|32.24|0.9294|
|spanplus  2x                       |   55.81|  0.0179|    0.60 GB| 2,219,195|-|-|
|mosr_t  2x                         |   39.14|  0.0255|    0.62 GB|   594,300|-|-|
|realcugan  2x                      |   34.81|  0.0287|    1.54 GB| 1,284,598|-|-|
|esrgan_lite  2x                    |   28.94|  0.0345|    0.35 GB| 5,023,747|-|-|
|lmlt_tiny  2x                      |   20.39|  0.0491|    0.46 GB|   239,340|32.04|0.9273|
|artcnn  2x                         |   12.55|  0.0797|    0.60 GB| 3,832,908|-|-|
|lmlt_base  2x                      |   11.84|  0.0845|    0.63 GB|   652,332|32.52|0.9316|
|plksr_tiny  2x                     |    9.36|  0.1068|    0.41 GB| 2,349,772|32.58|0.9328|
|esrgan  2x                         |    8.70|  0.1149|    0.69 GB|16,703,171|-|-|
|lmlt_large  2x                     |    8.42|  0.1188|    0.87 GB| 1,268,076|32.75|0.9336|
|scunet_aaf6aa  2x                  |    7.05|  0.1418|    1.45 GB|15,170,540|-|-|
|mosr  2x                           |    6.64|  0.1505|    0.83 GB| 4,266,828|-|-|
|eimn_a  2x                         |    5.21|  0.1920|    1.51 GB|   860,098|33.15|0.9373|
|omnisr  2x                         |    4.92|  0.2033|    1.37 GB|   784,604|33.3|0.9386|
|eimn_l  2x                         |    4.56|  0.2194|    1.51 GB|   981,724|33.23|0.9381|
|hit_sir  2x                        |    3.16|  0.3166|    2.00 GB|   772,064|33.02|0.9365|
|hit_sng  2x                        |    2.64|  0.3788|    2.00 GB| 1,012,584|33.01|0.936|
|plksr  2x                          |    2.58|  0.3880|    0.43 GB| 7,365,324|33.36|0.9395|
|hit_srf  2x                        |    2.57|  0.3888|    2.00 GB|   846,944|33.13|0.9372|
|realplksr pixelshuffle true 2x     |    2.36|  0.4233|    0.51 GB| 7,368,908|-|-|
|realplksr pixelshuffle false 2x    |    2.36|  0.4244|    0.51 GB| 7,368,908|-|-|
|realplksr dysample true 2x         |    2.35|  0.4258|    0.51 GB| 7,369,747|-|-|
|realplksr dysample false 2x        |    2.35|  0.4262|    0.51 GB| 7,369,747|-|-|
|atd_light  2x                      |    1.08|  0.9227|    3.63 GB|   753,204|33.27|0.9375|
|swinir_s  2x                       |    1.08|  0.9279|    1.69 GB|   910,152|32.76|0.934|
|srformer_light  2x                 |    1.06|  0.9447|    1.53 GB|   853,272|32.91|0.9353|
|swinir_m  2x                       |    0.70|  1.4339|    3.11 GB|11,752,487|33.81|0.9427|
|dat_light  2x                      |    0.61|  1.6339|    3.03 GB|   553,290|32.89|0.9346|
|hat_s  2x                          |    0.50|  1.9808|   10.84 GB| 9,473,471|34.31|0.9459|
|dat_s  2x                          |    0.46|  2.1883|    3.83 GB|11,064,419|34.12|0.9444|
|hat_m  2x                          |    0.45|  2.2440|   11.52 GB|20,624,795|34.45|0.9466|
|swinir_l  2x                       |    0.42|  2.3759|    4.17 GB|27,976,131|-|-|
|srformer  2x                       |    0.28|  3.5466|    3.86 GB|10,395,791|34.09|0.9449|
|dat_2  2x                          |    0.28|  3.5756|    4.90 GB|11,064,419|34.31|0.9457|
|dat  2x                            |    0.28|  3.6124|    4.91 GB|14,654,339|34.37|0.9458|
|atd  2x                            |    0.28|  3.6261|    7.93 GB|20,113,217|34.73|0.9476|
|rgt_s  2x                          |    0.28|  3.6340|   17.58 GB|10,051,055|34.32|0.9457|
|hat_l  2x                          |    0.23|  4.3181|   11.59 GB|40,698,863|35.09|0.9513|
|rgt  2x                            |    0.21|  4.8313|   17.62 GB|13,217,831|34.47|0.9467|
|drct  2x                           |    0.18|  5.4180|    7.01 GB|13,991,867|34.54|0.9474|
|drct_l  2x                         |    0.09| 10.7971|    7.13 GB|27,433,007|35.17|0.9516|
|drct_xl  2x                        |    0.08| 12.6104|    7.16 GB|31,913,387|-|-|
|tscunet  2x                        |-       |-       |-       |-         |-|-|

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  1x              |  757.23|  0.0013|    0.07 GB|    43,203|-|-|
|ultracompact  1x                   |  156.53|  0.0064|    0.17 GB|   299,523|-|-|
|spanplus_sts  1x                   |  143.86|  0.0070|    0.39 GB|   680,155|-|-|
|spanplus_s  1x                     |  134.63|  0.0074|    0.39 GB|   679,907|-|-|
|esrgan_lite  1x                    |   90.55|  0.0110|    0.11 GB| 5,034,115|-|-|
|compact  1x                        |   82.89|  0.0121|    0.17 GB|   595,459|-|-|
|spanplus_st  1x                    |   61.27|  0.0163|    0.58 GB| 2,217,243|-|-|
|span  1x                           |   60.31|  0.0166|    1.13 GB| 2,217,243|-|-|
|spanplus  1x                       |   59.70|  0.0167|    0.58 GB| 2,216,867|-|-|
|mosr_t  1x                         |   38.48|  0.0260|    0.60 GB|   590,403|-|-|
|esrgan  1x                         |   31.92|  0.0313|    0.23 GB|16,723,907|-|-|
|lmlt_tiny  1x                      |   20.33|  0.0492|    0.44 GB|   236,415|-|-|
|scunet_aaf6aa  1x                  |   15.30|  0.0654|    1.19 GB| 9,699,756|-|-|
|artcnn  1x                         |   12.53|  0.0798|    0.58 GB| 3,825,123|-|-|
|lmlt_base  1x                      |   11.83|  0.0846|    0.61 GB|   647,463|-|-|
|plksr_tiny  1x                     |    9.37|  0.1067|    0.39 GB| 2,344,579|-|-|
|lmlt_large  1x                     |    8.38|  0.1193|    0.85 GB| 1,261,263|-|-|
|mosr  1x                           |    6.61|  0.1513|    0.81 GB| 4,261,635|-|-|
|eimn_a  1x                         |    5.17|  0.1936|    1.49 GB|   854,905|-|-|
|omnisr  1x                         |    4.92|  0.2032|    1.35 GB|   779,411|-|-|
|eimn_l  1x                         |    4.52|  0.2212|    1.49 GB|   976,531|-|-|
|hit_sir  1x                        |    3.14|  0.3183|    1.97 GB|   767,195|-|-|
|hit_sng  1x                        |    2.63|  0.3803|    1.98 GB| 1,007,715|-|-|
|plksr  1x                          |    2.57|  0.3884|    0.41 GB| 7,360,131|-|-|
|hit_srf  1x                        |    2.56|  0.3904|    1.98 GB|   842,075|-|-|
|realplksr dysample true 1x         |    2.35|  0.4251|    0.49 GB| 7,363,757|-|-|
|realplksr pixelshuffle false 1x    |    2.35|  0.4255|    0.49 GB| 7,363,715|-|-|
|realplksr pixelshuffle true 1x     |    2.35|  0.4255|    0.49 GB| 7,363,715|-|-|
|realplksr dysample false 1x        |    2.35|  0.4262|    0.49 GB| 7,363,757|-|-|
|atd_light  1x                      |    1.09|  0.9188|    3.61 GB|   749,307|-|-|
|swinir_s  1x                       |    1.07|  0.9338|    1.67 GB|   905,283|-|-|
|srformer_light  1x                 |    1.05|  0.9498|    1.51 GB|   848,403|-|-|
|swinir_m  1x                       |    0.70|  1.4300|    3.10 GB|11,604,775|-|-|
|dat_light  1x                      |    0.62|  1.6164|    3.01 GB|   548,421|-|-|
|hat_s  1x                          |    0.51|  1.9609|   10.82 GB| 9,325,759|-|-|
|dat_s  1x                          |    0.46|  2.1725|    3.81 GB|10,916,707|-|-|
|hat_m  1x                          |    0.45|  2.2299|   11.50 GB|20,477,083|-|-|
|swinir_l  1x                       |    0.42|  2.3871|    4.16 GB|27,976,131|-|-|
|srformer  1x                       |    0.28|  3.5344|    3.84 GB|10,248,079|-|-|
|dat_2  1x                          |    0.28|  3.5506|    4.88 GB|10,916,707|-|-|
|atd  1x                            |    0.28|  3.6020|    7.91 GB|19,965,505|-|-|
|dat  1x                            |    0.28|  3.6024|    4.89 GB|14,506,627|-|-|
|rgt_s  1x                          |    0.28|  3.6323|   17.55 GB| 9,903,343|-|-|
|hat_l  1x                          |    0.23|  4.3105|   11.57 GB|40,551,151|-|-|
|rgt  1x                            |    0.21|  4.8457|   17.60 GB|13,070,119|-|-|
|drct  1x                           |    0.19|  5.4018|    6.99 GB|13,844,155|-|-|
|drct_l  1x                         |    0.09| 10.7298|    7.10 GB|27,285,295|-|-|
|drct_xl  1x                        |    0.08| 12.5141|    7.14 GB|31,765,675|-|-|
|realcugan  1x                      |-       |-       |-       |-         |-|-|
|tscunet  1x                        |-       |-       |-       |-         |-|-|

## By Architecture

### artcnn
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|artcnn  4x                         |   12.44|  0.0804|    0.69 GB| 3,864,048|-|-|
|artcnn  3x                         |   12.48|  0.0801|    0.64 GB| 3,845,883|-|-|
|artcnn  2x                         |   12.55|  0.0797|    0.60 GB| 3,832,908|-|-|
|artcnn  1x                         |   12.53|  0.0798|    0.58 GB| 3,825,123|-|-|

### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|atd  4x                            |    0.27|  3.6436|    7.94 GB|20,260,929|28.22|0.8414|
|atd  3x                            |    0.28|  3.6347|    7.98 GB|20,297,857|30.52|0.8924|
|atd  2x                            |    0.28|  3.6261|    7.93 GB|20,113,217|34.73|0.9476|
|atd  1x                            |    0.28|  3.6020|    7.91 GB|19,965,505|-|-|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|atd_light  4x                      |    1.09|  0.9208|    3.72 GB|   768,792|26.97|0.8107|
|atd_light  3x                      |    1.08|  0.9241|    3.67 GB|   759,699|29.17|0.8709|
|atd_light  2x                      |    1.08|  0.9227|    3.63 GB|   753,204|33.27|0.9375|
|atd_light  1x                      |    1.09|  0.9188|    3.61 GB|   749,307|-|-|

### compact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|compact  4x                        |   78.28|  0.0128|    0.27 GB|   621,424|-|-|
|compact  3x                        |   81.34|  0.0123|    0.22 GB|   609,307|-|-|
|compact  2x                        |   82.72|  0.0121|    0.19 GB|   600,652|-|-|
|compact  1x                        |   82.89|  0.0121|    0.17 GB|   595,459|-|-|

### dat
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat  4x                            |    0.28|  3.5956|    5.00 GB|14,802,051|27.87|0.8343|
|dat  3x                            |    0.28|  3.6080|    4.95 GB|14,838,979|30.18|0.8886|
|dat  2x                            |    0.28|  3.6124|    4.91 GB|14,654,339|34.37|0.9458|
|dat  1x                            |    0.28|  3.6024|    4.89 GB|14,506,627|-|-|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_2  4x                          |    0.28|  3.5858|    4.98 GB|11,212,131|27.86|0.8341|
|dat_2  3x                          |    0.28|  3.5789|    4.93 GB|11,249,059|30.13|0.8878|
|dat_2  2x                          |    0.28|  3.5756|    4.90 GB|11,064,419|34.31|0.9457|
|dat_2  1x                          |    0.28|  3.5506|    4.88 GB|10,916,707|-|-|

### dat_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_light  4x                      |    0.61|  1.6336|    3.11 GB|   572,766|26.64|0.8033|
|dat_light  3x                      |    0.62|  1.6182|    3.06 GB|   561,405|28.89|0.8666|
|dat_light  2x                      |    0.61|  1.6339|    3.03 GB|   553,290|32.89|0.9346|
|dat_light  1x                      |    0.62|  1.6164|    3.01 GB|   548,421|-|-|

### dat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_s  4x                          |    0.45|  2.2064|    3.91 GB|11,212,131|27.68|0.83|
|dat_s  3x                          |    0.45|  2.2032|    3.87 GB|11,249,059|29.98|0.8846|
|dat_s  2x                          |    0.46|  2.1883|    3.83 GB|11,064,419|34.12|0.9444|
|dat_s  1x                          |    0.46|  2.1725|    3.81 GB|10,916,707|-|-|

### drct
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct  4x                           |    0.18|  5.4291|    7.10 GB|14,139,579|28.06|0.8378|
|drct  3x                           |    0.18|  5.4090|    7.05 GB|14,176,507|30.34|0.891|
|drct  2x                           |    0.18|  5.4180|    7.01 GB|13,991,867|34.54|0.9474|
|drct  1x                           |    0.19|  5.4018|    6.99 GB|13,844,155|-|-|

### drct_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct_l  4x                         |    0.09| 10.8363|    7.21 GB|27,580,719|28.7|0.8508|
|drct_l  3x                         |    0.09| 10.8254|    7.16 GB|27,617,647|31.14|0.9004|
|drct_l  2x                         |    0.09| 10.7971|    7.13 GB|27,433,007|35.17|0.9516|
|drct_l  1x                         |    0.09| 10.7298|    7.10 GB|27,285,295|-|-|

### drct_xl
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct_xl  4x                        |    0.08| 12.6152|    7.25 GB|32,061,099|-|-|
|drct_xl  3x                        |    0.08| 12.6369|    7.20 GB|32,098,027|-|-|
|drct_xl  2x                        |    0.08| 12.6104|    7.16 GB|31,913,387|-|-|
|drct_xl  1x                        |    0.08| 12.5141|    7.14 GB|31,765,675|-|-|

### eimn_a
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|eimn_a  4x                         |    5.16|  0.1936|    1.59 GB|   880,870|26.68|0.8027|
|eimn_a  3x                         |    5.16|  0.1937|    1.54 GB|   868,753|28.87|0.866|
|eimn_a  2x                         |    5.21|  0.1920|    1.51 GB|   860,098|33.15|0.9373|
|eimn_a  1x                         |    5.17|  0.1936|    1.49 GB|   854,905|-|-|

### eimn_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|eimn_l  4x                         |    4.51|  0.2216|    1.59 GB| 1,002,496|26.88|0.8084|
|eimn_l  3x                         |    4.53|  0.2207|    1.54 GB|   990,379|29.05|0.8698|
|eimn_l  2x                         |    4.56|  0.2194|    1.51 GB|   981,724|33.23|0.9381|
|eimn_l  1x                         |    4.52|  0.2212|    1.49 GB|   976,531|-|-|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|esrgan  4x                         |    1.86|  0.5365|    2.53 GB|16,697,987|27.03|0.8153|
|esrgan  3x                         |    1.92|  0.5196|    1.46 GB|16,661,059|-|-|
|esrgan  2x                         |    8.70|  0.1149|    0.69 GB|16,703,171|-|-|
|esrgan  1x                         |   31.92|  0.0313|    0.23 GB|16,723,907|-|-|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|esrgan_lite  4x                    |    6.00|  0.1668|    1.31 GB| 5,021,155|-|-|
|esrgan_lite  3x                    |    6.30|  0.1586|    0.79 GB| 5,011,907|-|-|
|esrgan_lite  2x                    |   28.94|  0.0345|    0.35 GB| 5,023,747|-|-|
|esrgan_lite  1x                    |   90.55|  0.0110|    0.11 GB| 5,034,115|-|-|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_l  4x                          |    0.23|  4.3651|   11.67 GB|40,846,575|28.6|0.8498|
|hat_l  3x                          |    0.23|  4.3383|   11.63 GB|40,883,503|30.92|0.8981|
|hat_l  2x                          |    0.23|  4.3181|   11.59 GB|40,698,863|35.09|0.9513|
|hat_l  1x                          |    0.23|  4.3105|   11.57 GB|40,551,151|-|-|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_m  4x                          |    0.44|  2.2659|   11.60 GB|20,772,507|27.97|0.8368|
|hat_m  3x                          |    0.44|  2.2477|   11.55 GB|20,809,435|30.23|0.8896|
|hat_m  2x                          |    0.45|  2.2440|   11.52 GB|20,624,795|34.45|0.9466|
|hat_m  1x                          |    0.45|  2.2299|   11.50 GB|20,477,083|-|-|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_s  4x                          |    0.50|  2.0021|   10.92 GB| 9,621,183|27.87|0.8346|
|hat_s  3x                          |    0.51|  1.9798|   10.87 GB| 9,658,111|30.15|0.8879|
|hat_s  2x                          |    0.50|  1.9808|   10.84 GB| 9,473,471|34.31|0.9459|
|hat_s  1x                          |    0.51|  1.9609|   10.82 GB| 9,325,759|-|-|

### hit_sir
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_sir  4x                        |    3.13|  0.3190|    2.08 GB|   791,540|26.71|0.8045|
|hit_sir  3x                        |    3.14|  0.3186|    2.03 GB|   780,179|28.93|0.8673|
|hit_sir  2x                        |    3.16|  0.3166|    2.00 GB|   772,064|33.02|0.9365|
|hit_sir  1x                        |    3.14|  0.3183|    1.97 GB|   767,195|-|-|

### hit_sng
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_sng  4x                        |    2.63|  0.3808|    2.08 GB| 1,032,060|26.75|0.8053|
|hit_sng  3x                        |    2.62|  0.3810|    2.03 GB| 1,020,699|28.91|0.8671|
|hit_sng  2x                        |    2.64|  0.3788|    2.00 GB| 1,012,584|33.01|0.936|
|hit_sng  1x                        |    2.63|  0.3803|    1.98 GB| 1,007,715|-|-|

### hit_srf
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_srf  4x                        |    2.56|  0.3913|    2.08 GB|   866,420|26.8|0.8069|
|hit_srf  3x                        |    2.56|  0.3907|    2.03 GB|   855,059|28.99|0.8687|
|hit_srf  2x                        |    2.57|  0.3888|    2.00 GB|   846,944|33.13|0.9372|
|hit_srf  1x                        |    2.56|  0.3904|    1.98 GB|   842,075|-|-|

### lmlt_base
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_base  4x                      |   11.77|  0.0849|    0.72 GB|   671,808|26.44|0.7949|
|lmlt_base  3x                      |   11.79|  0.0848|    0.67 GB|   660,447|28.48|0.8581|
|lmlt_base  2x                      |   11.84|  0.0845|    0.63 GB|   652,332|32.52|0.9316|
|lmlt_base  1x                      |   11.83|  0.0846|    0.61 GB|   647,463|-|-|

### lmlt_large
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_large  4x                     |    8.36|  0.1196|    0.95 GB| 1,295,328|26.63|0.8001|
|lmlt_large  3x                     |    8.39|  0.1192|    0.90 GB| 1,279,431|28.72|0.8628|
|lmlt_large  2x                     |    8.42|  0.1188|    0.87 GB| 1,268,076|32.75|0.9336|
|lmlt_large  1x                     |    8.38|  0.1193|    0.85 GB| 1,261,263|-|-|

### lmlt_tiny
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_tiny  4x                      |   20.25|  0.0494|    0.54 GB|   251,040|26.08|0.7838|
|lmlt_tiny  3x                      |   20.45|  0.0489|    0.49 GB|   244,215|28.1|0.8503|
|lmlt_tiny  2x                      |   20.39|  0.0491|    0.46 GB|   239,340|32.04|0.9273|
|lmlt_tiny  1x                      |   20.33|  0.0492|    0.44 GB|   236,415|-|-|

### mosr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|mosr  4x                           |    6.58|  0.1519|    0.91 GB| 4,287,600|-|-|
|mosr  3x                           |    6.61|  0.1513|    0.86 GB| 4,275,483|-|-|
|mosr  2x                           |    6.64|  0.1505|    0.83 GB| 4,266,828|-|-|
|mosr  1x                           |    6.61|  0.1513|    0.81 GB| 4,261,635|-|-|

### mosr_t
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|mosr_t  4x                         |   38.02|  0.0263|    0.70 GB|   609,888|-|-|
|mosr_t  3x                         |   38.60|  0.0259|    0.65 GB|   600,795|-|-|
|mosr_t  2x                         |   39.14|  0.0255|    0.62 GB|   594,300|-|-|
|mosr_t  1x                         |   38.48|  0.0260|    0.60 GB|   590,403|-|-|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|omnisr  4x                         |    4.88|  0.2049|    1.45 GB|   805,376|26.95|0.8105|
|omnisr  3x                         |    4.88|  0.2051|    1.40 GB|   793,259|29.12|0.8712|
|omnisr  2x                         |    4.92|  0.2033|    1.37 GB|   784,604|33.3|0.9386|
|omnisr  1x                         |    4.92|  0.2032|    1.35 GB|   779,411|-|-|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|plksr  4x                          |    2.58|  0.3879|    0.52 GB| 7,386,096|26.85|0.8097|
|plksr  3x                          |    2.57|  0.3889|    0.47 GB| 7,373,979|29.1|0.8713|
|plksr  2x                          |    2.58|  0.3880|    0.43 GB| 7,365,324|33.36|0.9395|
|plksr  1x                          |    2.57|  0.3884|    0.41 GB| 7,360,131|-|-|

### plksr_tiny
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|plksr_tiny  4x                     |    9.31|  0.1074|    0.50 GB| 2,370,544|26.34|0.7942|
|plksr_tiny  3x                     |    9.33|  0.1072|    0.45 GB| 2,358,427|28.51|0.8599|
|plksr_tiny  2x                     |    9.36|  0.1068|    0.41 GB| 2,349,772|32.58|0.9328|
|plksr_tiny  1x                     |    9.37|  0.1067|    0.39 GB| 2,344,579|-|-|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realcugan  4x                      |   26.79|  0.0373|    1.93 GB| 1,406,812|-|-|
|realcugan  3x                      |   16.37|  0.0611|    3.43 GB| 1,286,326|-|-|
|realcugan  2x                      |   34.81|  0.0287|    1.54 GB| 1,284,598|-|-|
|realcugan  1x                      |-       |-       |-       |-         |-|-|

### realplksr dysample false
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr dysample false 4x        |    2.30|  0.4346|    1.43 GB| 7,402,243|-|-|
|realplksr dysample false 3x        |    2.33|  0.4290|    0.56 GB| 7,380,617|-|-|
|realplksr dysample false 2x        |    2.35|  0.4262|    0.51 GB| 7,369,747|-|-|
|realplksr dysample false 1x        |    2.35|  0.4262|    0.49 GB| 7,363,757|-|-|

### realplksr dysample true
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr dysample true 4x         |    2.31|  0.4332|    1.43 GB| 7,402,243|-|-|
|realplksr dysample true 3x         |    2.34|  0.4280|    0.56 GB| 7,380,617|-|-|
|realplksr dysample true 2x         |    2.35|  0.4258|    0.51 GB| 7,369,747|-|-|
|realplksr dysample true 1x         |    2.35|  0.4251|    0.49 GB| 7,363,757|-|-|

### realplksr pixelshuffle false
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle false 4x    |    2.35|  0.4255|    0.59 GB| 7,389,680|-|-|
|realplksr pixelshuffle false 3x    |    2.35|  0.4249|    0.54 GB| 7,377,563|-|-|
|realplksr pixelshuffle false 2x    |    2.36|  0.4244|    0.51 GB| 7,368,908|-|-|
|realplksr pixelshuffle false 1x    |    2.35|  0.4255|    0.49 GB| 7,363,715|-|-|

### realplksr pixelshuffle true
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle true 4x     |    2.35|  0.4254|    0.59 GB| 7,389,680|-|-|
|realplksr pixelshuffle true 3x     |    2.35|  0.4259|    0.54 GB| 7,377,563|-|-|
|realplksr pixelshuffle true 2x     |    2.36|  0.4233|    0.51 GB| 7,368,908|-|-|
|realplksr pixelshuffle true 1x     |    2.35|  0.4255|    0.49 GB| 7,363,715|-|-|

### rgt
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt  4x                            |    0.21|  4.8629|   17.70 GB|13,365,543|27.98|0.8369|
|rgt  3x                            |    0.21|  4.7731|   17.65 GB|13,402,471|30.28|0.8899|
|rgt  2x                            |    0.21|  4.8313|   17.62 GB|13,217,831|34.47|0.9467|
|rgt  1x                            |    0.21|  4.8457|   17.60 GB|13,070,119|-|-|

### rgt_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt_s  4x                          |    0.27|  3.6629|   17.66 GB|10,198,767|27.89|0.8347|
|rgt_s  3x                          |    0.27|  3.6497|   17.61 GB|10,235,695|30.18|0.8884|
|rgt_s  2x                          |    0.28|  3.6340|   17.58 GB|10,051,055|34.32|0.9457|
|rgt_s  1x                          |    0.28|  3.6323|   17.55 GB| 9,903,343|-|-|

### scunet_aaf6aa
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|scunet_aaf6aa  4x                  |    5.65|  0.1770|    3.58 GB|15,207,468|-|-|
|scunet_aaf6aa  3x                  |-       |-       |-       |-         |-|-|
|scunet_aaf6aa  2x                  |    7.05|  0.1418|    1.45 GB|15,170,540|-|-|
|scunet_aaf6aa  1x                  |   15.30|  0.0654|    1.19 GB| 9,699,756|-|-|

### span
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|span  4x                           |   60.23|  0.0166|    1.23 GB| 2,236,728|26.18|0.7879|
|span  3x                           |   60.66|  0.0165|    1.19 GB| 2,227,635|-|-|
|span  2x                           |   60.95|  0.0164|    1.15 GB| 2,221,140|32.24|0.9294|
|span  1x                           |   60.31|  0.0166|    1.13 GB| 2,217,243|-|-|

### spanplus
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus  4x                       |   40.42|  0.0247|    1.43 GB| 2,228,507|-|-|
|spanplus  3x                       |   47.70|  0.0210|    0.81 GB| 2,223,075|-|-|
|spanplus  2x                       |   55.81|  0.0179|    0.60 GB| 2,219,195|-|-|
|spanplus  1x                       |   59.70|  0.0167|    0.58 GB| 2,216,867|-|-|

### spanplus_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_s  4x                     |   67.60|  0.0148|    1.09 GB|   687,707|-|-|
|spanplus_s  3x                     |   87.90|  0.0114|    0.64 GB|   684,067|-|-|
|spanplus_s  2x                     |  117.45|  0.0085|    0.41 GB|   681,467|-|-|
|spanplus_s  1x                     |  134.63|  0.0074|    0.39 GB|   679,907|-|-|

### spanplus_st
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_st  4x                    |   60.49|  0.0165|    0.68 GB| 2,236,728|-|-|
|spanplus_st  3x                    |   60.70|  0.0165|    0.63 GB| 2,227,635|-|-|
|spanplus_st  2x                    |   61.55|  0.0162|    0.60 GB| 2,221,140|-|-|
|spanplus_st  1x                    |   61.27|  0.0163|    0.58 GB| 2,217,243|-|-|

### spanplus_sts
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_sts  4x                   |  138.89|  0.0072|    0.49 GB|   693,160|-|-|
|spanplus_sts  3x                   |  147.29|  0.0068|    0.44 GB|   687,091|-|-|
|spanplus_sts  2x                   |  149.64|  0.0067|    0.41 GB|   682,756|-|-|
|spanplus_sts  1x                   |  143.86|  0.0070|    0.39 GB|   680,155|-|-|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|srformer  4x                       |    0.28|  3.5163|    3.95 GB|10,543,503|27.68|0.8311|
|srformer  3x                       |    0.28|  3.5288|    3.90 GB|10,580,431|30.04|0.8865|
|srformer  2x                       |    0.28|  3.5466|    3.86 GB|10,395,791|34.09|0.9449|
|srformer  1x                       |    0.28|  3.5344|    3.84 GB|10,248,079|-|-|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|srformer_light  4x                 |    1.06|  0.9473|    1.61 GB|   872,748|26.67|0.8032|
|srformer_light  3x                 |    1.06|  0.9472|    1.56 GB|   861,387|28.81|0.8655|
|srformer_light  2x                 |    1.06|  0.9447|    1.53 GB|   853,272|32.91|0.9353|
|srformer_light  1x                 |    1.05|  0.9498|    1.51 GB|   848,403|-|-|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  4x              |  558.14|  0.0018|    0.23 GB|    52,968|-|-|
|superultracompact  3x              |  736.65|  0.0014|    0.14 GB|    48,411|-|-|
|superultracompact  2x              |  788.85|  0.0013|    0.09 GB|    45,156|-|-|
|superultracompact  1x              |  757.23|  0.0013|    0.07 GB|    43,203|-|-|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_l  4x                       |    0.41|  2.4141|    4.25 GB|28,013,059|-|-|
|swinir_l  3x                       |-       |-       |-       |-         |-|-|
|swinir_l  2x                       |    0.42|  2.3759|    4.17 GB|27,976,131|-|-|
|swinir_l  1x                       |    0.42|  2.3871|    4.16 GB|27,976,131|-|-|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_m  4x                       |    0.69|  1.4465|    3.19 GB|11,900,199|27.45|0.8254|
|swinir_m  3x                       |    0.70|  1.4351|    3.12 GB|11,937,127|29.75|0.8826|
|swinir_m  2x                       |    0.70|  1.4339|    3.11 GB|11,752,487|33.81|0.9427|
|swinir_m  1x                       |    0.70|  1.4300|    3.10 GB|11,604,775|-|-|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_s  4x                       |    1.08|  0.9283|    1.78 GB|   929,628|26.47|0.798|
|swinir_s  3x                       |    1.07|  0.9356|    1.73 GB|   918,267|28.66|0.8624|
|swinir_s  2x                       |    1.08|  0.9279|    1.69 GB|   910,152|32.76|0.934|
|swinir_s  1x                       |    1.07|  0.9338|    1.67 GB|   905,283|-|-|

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|ultracompact  4x                   |  141.02|  0.0071|    0.27 GB|   325,488|-|-|
|ultracompact  3x                   |  152.16|  0.0066|    0.22 GB|   313,371|-|-|
|ultracompact  2x                   |  155.81|  0.0064|    0.19 GB|   304,716|-|-|
|ultracompact  1x                   |  156.53|  0.0064|    0.17 GB|   299,523|-|-|