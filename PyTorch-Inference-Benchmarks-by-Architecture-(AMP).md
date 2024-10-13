All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

PSNR and SSIM scores are a rough measure of quality, higher is better. These scores should not be taken as an absolute that one architecture is better than another. Metrics are calculated using the officially released models optimized on L1 loss, and most are trained on the DF2K training dataset. PSNR and SSIM are calculated on the Y channel of the Urban100 validation dataset, one of the standard research validation sets. 
## By Scale
### 4x scale
640x480 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt  4x                            |-       |-       |-       |-         |-|-|
|rgt_s  4x                          |-       |-       |-       |-         |-|-|
|tscunet  4x                        |-       |-       |-       |-         |-|-|
|atd  4x bf16                       |    0.35|  2.8515|    6.42 GB|20,260,929|28.22|0.8414|
|atd_light  4x bf16                 |    1.27|  0.7851|    3.36 GB|   768,792|26.97|0.8107|
|dat  4x bf16                       |    0.29|  3.4366|    3.99 GB|14,802,051|27.87|0.8343|
|dat_s  4x bf16                     |    0.59|  1.6944|    2.90 GB|11,212,131|27.68|0.83|
|dat_2  4x bf16                     |    0.29|  3.4438|    3.97 GB|11,212,131|27.86|0.8341|
|dat_light  4x bf16                 |    0.65|  1.5346|    2.77 GB|   572,766|26.64|0.8033|
|drct  4x bf16                      |    0.19|  5.2135|    6.33 GB|14,139,579|28.06|0.8378|
|drct_l  4x bf16                    |    0.10| 10.3816|    6.47 GB|27,580,719|28.7|0.8508|
|drct_xl  4x bf16                   |    0.08| 12.1872|    6.52 GB|32,061,099|-|-|
|hat_l  4x bf16                     |    0.29|  3.4915|   10.46 GB|40,846,575|28.6|0.8498|
|hat_m  4x bf16                     |    0.55|  1.8317|   10.35 GB|20,772,507|27.97|0.8368|
|hat_s  4x bf16                     |    0.63|  1.5971|    9.91 GB| 9,621,183|27.87|0.8346|
|srformer  4x bf16                  |    0.29|  3.4296|    3.68 GB|10,543,503|27.68|0.8311|
|srformer_light  4x bf16            |    1.10|  0.9114|    1.52 GB|   872,748|26.67|0.8032|
|swinir_l  4x bf16                  |    0.48|  2.0922|    3.94 GB|28,013,059|-|-|
|swinir_m  4x bf16                  |    0.72|  1.3926|    2.70 GB|11,900,199|27.45|0.8254|
|swinir_s  4x bf16                  |    1.10|  0.9120|    1.61 GB|   929,628|26.47|0.798|
|hit_sir  4x bf16                   |    5.25|  0.1904|    1.37 GB|   791,540|26.71|0.8045|
|hit_sng  4x bf16                   |    4.08|  0.2448|    1.40 GB| 1,032,060|26.75|0.8053|
|hit_srf  4x bf16                   |    4.23|  0.2366|    1.40 GB|   866,420|26.8|0.8069|
|omnisr  4x fp16                    |    7.74|  0.1292|    1.24 GB|   805,376|26.95|0.8105|
|plksr  4x fp16                     |   11.93|  0.0838|    0.39 GB| 7,386,096|26.85|0.8097|
|plksr_tiny  4x fp16                |   36.87|  0.0271|    0.39 GB| 2,370,544|26.34|0.7942|
|realcugan  4x fp16                 |   43.99|  0.0227|    1.30 GB| 1,406,812|-|-|
|esrgan  4x fp16                    |    3.14|  0.3187|    3.68 GB|16,697,987|27.03|0.8153|
|esrgan_lite  4x fp16               |    8.42|  0.1187|    1.29 GB| 5,021,155|-|-|
|span  4x fp16                      |  101.32|  0.0099|    0.63 GB| 2,236,728|26.18|0.7879|
|compact  4x fp16                   |  137.74|  0.0073|    0.25 GB|   621,424|-|-|
|ultracompact  4x fp16              |  250.50|  0.0040|    0.22 GB|   325,488|-|-|
|superultracompact  4x fp16         |  755.29|  0.0013|    0.15 GB|    52,968|-|-|
|artcnn  4x fp16                    |   20.00|  0.0500|    0.45 GB| 3,864,048|-|-|
|eimn_l  4x fp16                    |    7.28|  0.1374|    0.92 GB| 1,002,496|26.88|0.8084|
|eimn_a  4x fp16                    |    8.30|  0.1205|    0.92 GB|   880,870|26.68|0.8027|
|lmlt_base  4x fp16                 |   15.06|  0.0664|    0.69 GB|   671,808|26.44|0.7949|
|lmlt_large  4x fp16                |   10.29|  0.0972|    0.90 GB| 1,295,328|26.63|0.8001|
|lmlt_tiny  4x fp16                 |   28.63|  0.0349|    0.40 GB|   251,040|26.08|0.7838|
|mosr  4x fp16                      |    9.22|  0.1084|    0.53 GB| 4,287,600|-|-|
|mosr_t  4x fp16                    |   53.61|  0.0187|    0.40 GB|   609,888|-|-|
|realplksr dysample false 4x fp16   |    7.83|  0.1277|    1.80 GB| 7,402,243|-|-|
|realplksr pixelshuffle false 4x fp16|    8.44|  0.1185|    0.47 GB| 7,389,680|-|-|
|realplksr dysample true 4x fp16    |    7.81|  0.1280|    1.83 GB| 7,402,243|-|-|
|realplksr pixelshuffle true 4x fp16|    8.43|  0.1186|    0.47 GB| 7,389,680|-|-|
|scunet_aaf6aa  4x fp16             |    8.46|  0.1182|    4.98 GB|15,207,468|-|-|
|spanplus  4x fp16                  |   52.42|  0.0191|    1.75 GB| 2,228,507|-|-|
|spanplus_sts  4x fp16              |  164.58|  0.0061|    0.25 GB|   693,160|-|-|
|spanplus_s  4x fp16                |   72.91|  0.0137|    1.29 GB|   687,707|-|-|
|spanplus_st  4x fp16               |  101.53|  0.0098|    0.35 GB| 2,236,728|-|-|

### 3x scale
640x480 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt  3x                            |-       |-       |-       |-         |-|-|
|rgt_s  3x                          |-       |-       |-       |-         |-|-|
|swinir_l  3x                       |-       |-       |-       |-         |-|-|
|scunet_aaf6aa  3x                  |-       |-       |-       |-         |-|-|
|tscunet  3x                        |-       |-       |-       |-         |-|-|
|atd  3x bf16                       |    0.35|  2.8424|    6.43 GB|20,297,857|30.52|0.8924|
|atd_light  3x bf16                 |    1.27|  0.7891|    3.31 GB|   759,699|29.17|0.8709|
|dat  3x bf16                       |    0.29|  3.4314|    3.95 GB|14,838,979|30.18|0.8886|
|dat_s  3x bf16                     |    0.60|  1.6785|    2.85 GB|11,249,059|29.98|0.8846|
|dat_2  3x bf16                     |    0.29|  3.4222|    3.93 GB|11,249,059|30.13|0.8878|
|dat_light  3x bf16                 |    0.66|  1.5215|    2.72 GB|   561,405|28.89|0.8666|
|drct  3x bf16                      |    0.19|  5.2175|    6.28 GB|14,176,507|30.34|0.891|
|drct_l  3x bf16                    |    0.10| 10.3707|    6.42 GB|27,617,647|31.14|0.9004|
|drct_xl  3x bf16                   |    0.08| 12.6175|    6.47 GB|32,098,027|-|-|
|hat_l  3x bf16                     |    0.29|  3.4808|   10.42 GB|40,883,503|30.92|0.8981|
|hat_m  3x bf16                     |    0.55|  1.8194|   10.30 GB|20,809,435|30.23|0.8896|
|hat_s  3x bf16                     |    0.63|  1.5751|    9.86 GB| 9,658,111|30.15|0.8879|
|srformer  3x bf16                  |    0.28|  3.5709|    3.64 GB|10,580,431|30.04|0.8865|
|srformer_light  3x bf16            |    1.06|  0.9416|    1.48 GB|   861,387|28.81|0.8655|
|swinir_m  3x bf16                  |    0.69|  1.4400|    2.63 GB|11,937,127|29.75|0.8826|
|swinir_s  3x bf16                  |    1.06|  0.9413|    1.56 GB|   918,267|28.66|0.8624|
|hit_sir  3x bf16                   |    5.27|  0.1898|    1.33 GB|   780,179|28.93|0.8673|
|hit_sng  3x bf16                   |    4.10|  0.2442|    1.35 GB| 1,020,699|28.91|0.8671|
|hit_srf  3x bf16                   |    4.22|  0.2372|    1.35 GB|   855,059|28.99|0.8687|
|omnisr  3x fp16                    |    7.75|  0.1291|    1.20 GB|   793,259|29.12|0.8712|
|plksr  3x fp16                     |   12.05|  0.0830|    0.36 GB| 7,373,979|29.1|0.8713|
|plksr_tiny  3x fp16                |   37.10|  0.0270|    0.34 GB| 2,358,427|28.51|0.8599|
|realcugan  3x fp16                 |   25.07|  0.0399|    2.40 GB| 1,286,326|-|-|
|esrgan  3x fp16                    |    3.34|  0.2996|    2.12 GB|16,661,059|-|-|
|esrgan_lite  3x fp16               |    9.12|  0.1096|    0.75 GB| 5,011,907|-|-|
|span  3x fp16                      |   93.52|  0.0107|    0.61 GB| 2,227,635|-|-|
|compact  3x fp16                   |  141.16|  0.0071|    0.21 GB|   609,307|-|-|
|ultracompact  3x fp16              |  262.33|  0.0038|    0.19 GB|   313,371|-|-|
|superultracompact  3x fp16         |  864.68|  0.0012|    0.10 GB|    48,411|-|-|
|artcnn  3x fp16                    |   19.69|  0.0508|    0.41 GB| 3,845,883|-|-|
|eimn_l  3x fp16                    |    7.27|  0.1376|    0.89 GB|   990,379|29.05|0.8698|
|eimn_a  3x fp16                    |    8.33|  0.1200|    0.89 GB|   868,753|28.87|0.866|
|lmlt_base  3x fp16                 |   15.15|  0.0660|    0.65 GB|   660,447|28.48|0.8581|
|lmlt_large  3x fp16                |   10.31|  0.0970|    0.88 GB| 1,279,431|28.72|0.8628|
|lmlt_tiny  3x fp16                 |   28.74|  0.0348|    0.38 GB|   244,215|28.1|0.8503|
|mosr  3x fp16                      |    9.24|  0.1082|    0.51 GB| 4,275,483|-|-|
|mosr_t  3x fp16                    |   53.14|  0.0188|    0.38 GB|   600,795|-|-|
|realplksr dysample false 3x fp16   |    8.18|  0.1223|    0.67 GB| 7,380,617|-|-|
|realplksr pixelshuffle false 3x fp16|    8.40|  0.1190|    0.43 GB| 7,377,563|-|-|
|realplksr dysample true 3x fp16    |    8.17|  0.1224|    0.69 GB| 7,380,617|-|-|
|realplksr pixelshuffle true 3x fp16|    8.40|  0.1190|    0.43 GB| 7,377,563|-|-|
|spanplus  3x fp16                  |   67.37|  0.0148|    1.00 GB| 2,223,075|-|-|
|spanplus_sts  3x fp16              |  169.15|  0.0059|    0.23 GB|   687,091|-|-|
|spanplus_s  3x fp16                |   96.00|  0.0104|    0.74 GB|   684,067|-|-|
|spanplus_st  3x fp16               |  103.46|  0.0097|    0.33 GB| 2,227,635|-|-|

### 2x scale
640x480 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt  2x                            |-       |-       |-       |-         |-|-|
|rgt_s  2x                          |-       |-       |-       |-         |-|-|
|tscunet  2x                        |-       |-       |-       |-         |-|-|
|atd  2x bf16                       |    0.35|  2.8412|    6.40 GB|20,113,217|34.73|0.9476|
|atd_light  2x bf16                 |    1.26|  0.7950|    3.28 GB|   753,204|33.27|0.9375|
|dat  2x bf16                       |    0.29|  3.4806|    3.91 GB|14,654,339|34.37|0.9458|
|dat_s  2x bf16                     |    0.58|  1.7313|    2.82 GB|11,064,419|34.12|0.9444|
|dat_2  2x bf16                     |    0.29|  3.4910|    3.89 GB|11,064,419|34.31|0.9457|
|dat_light  2x bf16                 |    0.64|  1.5637|    2.68 GB|   553,290|32.89|0.9346|
|drct  2x bf16                      |    0.19|  5.2467|    6.25 GB|13,991,867|34.54|0.9474|
|drct_l  2x bf16                    |    0.09| 10.5954|    6.39 GB|27,433,007|35.17|0.9516|
|drct_xl  2x bf16                   |    0.08| 12.5456|    6.43 GB|31,913,387|-|-|
|hat_l  2x bf16                     |    0.29|  3.4886|   10.38 GB|40,698,863|35.09|0.9513|
|hat_m  2x bf16                     |    0.55|  1.8266|   10.27 GB|20,624,795|34.45|0.9466|
|hat_s  2x bf16                     |    0.63|  1.5906|    9.83 GB| 9,473,471|34.31|0.9459|
|srformer  2x bf16                  |    0.28|  3.5595|    3.61 GB|10,395,791|34.09|0.9449|
|srformer_light  2x bf16            |    1.05|  0.9507|    1.44 GB|   853,272|32.91|0.9353|
|swinir_l  2x bf16                  |    0.47|  2.1211|    3.52 GB|27,976,131|-|-|
|swinir_m  2x bf16                  |    0.70|  1.4210|    2.61 GB|11,752,487|33.81|0.9427|
|swinir_s  2x bf16                  |    1.07|  0.9316|    1.53 GB|   910,152|32.76|0.934|
|hit_sir  2x bf16                   |    5.26|  0.1900|    1.31 GB|   772,064|33.02|0.9365|
|hit_sng  2x bf16                   |    4.09|  0.2444|    1.32 GB| 1,012,584|33.01|0.936|
|hit_srf  2x bf16                   |    4.22|  0.2368|    1.32 GB|   846,944|33.13|0.9372|
|omnisr  2x fp16                    |    7.78|  0.1286|    1.17 GB|   784,604|33.3|0.9386|
|plksr  2x fp16                     |   12.02|  0.0832|    0.33 GB| 7,365,324|33.36|0.9395|
|plksr_tiny  2x fp16                |   37.28|  0.0268|    0.31 GB| 2,349,772|32.58|0.9328|
|realcugan  2x fp16                 |   59.40|  0.0168|    1.08 GB| 1,284,598|-|-|
|esrgan  2x fp16                    |   17.71|  0.0565|    1.00 GB|16,703,171|-|-|
|esrgan_lite  2x fp16               |   45.38|  0.0220|    0.36 GB| 5,023,747|-|-|
|span  2x fp16                      |  102.03|  0.0098|    0.59 GB| 2,221,140|32.24|0.9294|
|compact  2x fp16                   |  144.05|  0.0069|    0.18 GB|   600,652|-|-|
|ultracompact  2x fp16              |  267.95|  0.0037|    0.18 GB|   304,716|-|-|
|superultracompact  2x fp16         |  943.40|  0.0011|    0.08 GB|    45,156|-|-|
|artcnn  2x fp16                    |   20.58|  0.0486|    0.38 GB| 3,832,908|-|-|
|eimn_l  2x fp16                    |    7.27|  0.1376|    0.88 GB|   981,724|33.23|0.9381|
|eimn_a  2x fp16                    |    8.32|  0.1202|    0.87 GB|   860,098|33.15|0.9373|
|lmlt_base  2x fp16                 |   15.06|  0.0664|    0.63 GB|   652,332|32.52|0.9316|
|lmlt_large  2x fp16                |   10.33|  0.0968|    0.86 GB| 1,268,076|32.75|0.9336|
|lmlt_tiny  2x fp16                 |   28.57|  0.0350|    0.36 GB|   239,340|32.04|0.9273|
|mosr  2x fp16                      |    9.26|  0.1080|    0.49 GB| 4,266,828|-|-|
|mosr_t  2x fp16                    |   53.19|  0.0188|    0.36 GB|   594,300|-|-|
|realplksr dysample false 2x fp16   |    8.32|  0.1202|    0.40 GB| 7,369,747|-|-|
|realplksr pixelshuffle false 2x fp16|    8.42|  0.1188|    0.41 GB| 7,368,908|-|-|
|realplksr dysample true 2x fp16    |    8.33|  0.1200|    0.41 GB| 7,369,747|-|-|
|realplksr pixelshuffle true 2x fp16|    8.43|  0.1186|    0.41 GB| 7,368,908|-|-|
|scunet_aaf6aa  2x fp16             |   11.57|  0.0864|    1.43 GB|15,170,540|-|-|
|spanplus  2x fp16                  |   74.26|  0.0135|    0.47 GB| 2,219,195|-|-|
|spanplus_sts  2x fp16              |  158.43|  0.0063|    0.21 GB|   682,756|-|-|
|spanplus_s  2x fp16                |   75.05|  0.0133|    0.35 GB|   681,467|-|-|
|spanplus_st  2x fp16               |   83.75|  0.0119|    0.31 GB| 2,221,140|-|-|

### 1x scale
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realcugan  1x                      |-       |-       |-       |-         |-|-|
|rgt  1x                            |-       |-       |-       |-         |-|-|
|rgt_s  1x                          |-       |-       |-       |-         |-|-|
|tscunet  1x                        |-       |-       |-       |-         |-|-|
|atd  1x bf16                       |    0.35|  2.8547|    6.38 GB|19,965,505|-|-|
|atd_light  1x bf16                 |    1.28|  0.7829|    3.26 GB|   749,307|-|-|
|dat  1x bf16                       |    0.29|  3.4538|    3.89 GB|14,506,627|-|-|
|dat_s  1x bf16                     |    0.59|  1.6932|    2.80 GB|10,916,707|-|-|
|dat_2  1x bf16                     |    0.29|  3.4329|    3.87 GB|10,916,707|-|-|
|dat_light  1x bf16                 |    0.66|  1.5222|    2.66 GB|   548,421|-|-|
|drct  1x bf16                      |    0.19|  5.1910|    6.23 GB|13,844,155|-|-|
|drct_l  1x bf16                    |    0.10| 10.3413|    6.37 GB|27,285,295|-|-|
|drct_xl  1x bf16                   |    0.08| 12.0688|    6.41 GB|31,765,675|-|-|
|hat_l  1x bf16                     |    0.29|  3.4422|   10.36 GB|40,551,151|-|-|
|hat_m  1x bf16                     |    0.56|  1.7931|   10.25 GB|20,477,083|-|-|
|hat_s  1x bf16                     |    0.64|  1.5572|    9.80 GB| 9,325,759|-|-|
|srformer  1x bf16                  |    0.29|  3.4015|    3.60 GB|10,248,079|-|-|
|srformer_light  1x bf16            |    1.11|  0.9041|    1.42 GB|   848,403|-|-|
|swinir_l  1x bf16                  |    0.49|  2.0317|    3.52 GB|27,976,131|-|-|
|swinir_m  1x bf16                  |    0.74|  1.3595|    2.60 GB|11,604,775|-|-|
|swinir_s  1x bf16                  |    1.12|  0.8943|    1.50 GB|   905,283|-|-|
|hit_sir  1x bf16                   |    5.31|  0.1884|    1.29 GB|   767,195|-|-|
|hit_sng  1x bf16                   |    4.13|  0.2420|    1.30 GB| 1,007,715|-|-|
|hit_srf  1x bf16                   |    4.25|  0.2353|    1.29 GB|   842,075|-|-|
|omnisr  1x fp16                    |    7.82|  0.1279|    1.16 GB|   779,411|-|-|
|plksr  1x fp16                     |   12.02|  0.0832|    0.32 GB| 7,360,131|-|-|
|plksr_tiny  1x fp16                |   37.53|  0.0266|    0.29 GB| 2,344,579|-|-|
|esrgan  1x fp16                    |   39.68|  0.0252|    0.34 GB|16,723,907|-|-|
|esrgan_lite  1x fp16               |   76.92|  0.0130|    0.16 GB| 5,034,115|-|-|
|span  1x fp16                      |   84.83|  0.0118|    0.58 GB| 2,217,243|-|-|
|compact  1x fp16                   |  144.99|  0.0069|    0.17 GB|   595,459|-|-|
|ultracompact  1x fp16              |  275.03|  0.0036|    0.16 GB|   299,523|-|-|
|superultracompact  1x fp16         |  946.95|  0.0011|    0.07 GB|    43,203|-|-|
|artcnn  1x fp16                    |   20.20|  0.0495|    0.37 GB| 3,825,123|-|-|
|eimn_l  1x fp16                    |    7.35|  0.1361|    0.87 GB|   976,531|-|-|
|eimn_a  1x fp16                    |    8.39|  0.1192|    0.86 GB|   854,905|-|-|
|lmlt_base  1x fp16                 |   15.20|  0.0658|    0.61 GB|   647,463|-|-|
|lmlt_large  1x fp16                |   10.39|  0.0962|    0.85 GB| 1,261,263|-|-|
|lmlt_tiny  1x fp16                 |   29.07|  0.0344|    0.35 GB|   236,415|-|-|
|mosr  1x fp16                      |    9.29|  0.1076|    0.48 GB| 4,261,635|-|-|
|mosr_t  1x fp16                    |   54.35|  0.0184|    0.35 GB|   590,403|-|-|
|realplksr dysample false 1x fp16   |    8.45|  0.1184|    0.39 GB| 7,363,757|-|-|
|realplksr pixelshuffle false 1x fp16|    8.48|  0.1179|    0.39 GB| 7,363,715|-|-|
|realplksr dysample true 1x fp16    |    8.42|  0.1188|    0.39 GB| 7,363,757|-|-|
|realplksr pixelshuffle true 1x fp16|    8.47|  0.1180|    0.39 GB| 7,363,715|-|-|
|scunet_aaf6aa  1x fp16             |   27.16|  0.0368|    0.80 GB| 9,699,756|-|-|
|spanplus  1x fp16                  |   83.45|  0.0120|    0.30 GB| 2,216,867|-|-|
|spanplus_sts  1x fp16              |  155.91|  0.0064|    0.20 GB|   680,155|-|-|
|spanplus_s  1x fp16                |  150.27|  0.0067|    0.20 GB|   679,907|-|-|
|spanplus_st  1x fp16               |   99.47|  0.0101|    0.30 GB| 2,217,243|-|-|

## By Architecture

### artcnn
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|artcnn  4x fp16                    |   20.00|  0.0500|    0.45 GB| 3,864,048|-|-|
|artcnn  3x fp16                    |   19.69|  0.0508|    0.41 GB| 3,845,883|-|-|
|artcnn  2x fp16                    |   20.58|  0.0486|    0.38 GB| 3,832,908|-|-|
|artcnn  1x fp16                    |   20.20|  0.0495|    0.37 GB| 3,825,123|-|-|

### atd
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|atd  4x bf16                       |    0.35|  2.8515|    6.42 GB|20,260,929|28.22|0.8414|
|atd  3x bf16                       |    0.35|  2.8424|    6.43 GB|20,297,857|30.52|0.8924|
|atd  2x bf16                       |    0.35|  2.8412|    6.40 GB|20,113,217|34.73|0.9476|
|atd  1x bf16                       |    0.35|  2.8547|    6.38 GB|19,965,505|-|-|

### atd_light
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|atd_light  4x bf16                 |    1.27|  0.7851|    3.36 GB|   768,792|26.97|0.8107|
|atd_light  3x bf16                 |    1.27|  0.7891|    3.31 GB|   759,699|29.17|0.8709|
|atd_light  2x bf16                 |    1.26|  0.7950|    3.28 GB|   753,204|33.27|0.9375|
|atd_light  1x bf16                 |    1.28|  0.7829|    3.26 GB|   749,307|-|-|

### compact
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|compact  4x fp16                   |  137.74|  0.0073|    0.25 GB|   621,424|-|-|
|compact  3x fp16                   |  141.16|  0.0071|    0.21 GB|   609,307|-|-|
|compact  2x fp16                   |  144.05|  0.0069|    0.18 GB|   600,652|-|-|
|compact  1x fp16                   |  144.99|  0.0069|    0.17 GB|   595,459|-|-|

### dat
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat  4x bf16                       |    0.29|  3.4366|    3.99 GB|14,802,051|27.87|0.8343|
|dat  3x bf16                       |    0.29|  3.4314|    3.95 GB|14,838,979|30.18|0.8886|
|dat  2x bf16                       |    0.29|  3.4806|    3.91 GB|14,654,339|34.37|0.9458|
|dat  1x bf16                       |    0.29|  3.4538|    3.89 GB|14,506,627|-|-|

### dat_2
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_2  4x bf16                     |    0.29|  3.4438|    3.97 GB|11,212,131|27.86|0.8341|
|dat_2  3x bf16                     |    0.29|  3.4222|    3.93 GB|11,249,059|30.13|0.8878|
|dat_2  2x bf16                     |    0.29|  3.4910|    3.89 GB|11,064,419|34.31|0.9457|
|dat_2  1x bf16                     |    0.29|  3.4329|    3.87 GB|10,916,707|-|-|

### dat_light
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_light  4x bf16                 |    0.65|  1.5346|    2.77 GB|   572,766|26.64|0.8033|
|dat_light  3x bf16                 |    0.66|  1.5215|    2.72 GB|   561,405|28.89|0.8666|
|dat_light  2x bf16                 |    0.64|  1.5637|    2.68 GB|   553,290|32.89|0.9346|
|dat_light  1x bf16                 |    0.66|  1.5222|    2.66 GB|   548,421|-|-|

### dat_s
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|dat_s  4x bf16                     |    0.59|  1.6944|    2.90 GB|11,212,131|27.68|0.83|
|dat_s  3x bf16                     |    0.60|  1.6785|    2.85 GB|11,249,059|29.98|0.8846|
|dat_s  2x bf16                     |    0.58|  1.7313|    2.82 GB|11,064,419|34.12|0.9444|
|dat_s  1x bf16                     |    0.59|  1.6932|    2.80 GB|10,916,707|-|-|

### drct
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct  4x bf16                      |    0.19|  5.2135|    6.33 GB|14,139,579|28.06|0.8378|
|drct  3x bf16                      |    0.19|  5.2175|    6.28 GB|14,176,507|30.34|0.891|
|drct  2x bf16                      |    0.19|  5.2467|    6.25 GB|13,991,867|34.54|0.9474|
|drct  1x bf16                      |    0.19|  5.1910|    6.23 GB|13,844,155|-|-|

### drct_l
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct_l  4x bf16                    |    0.10| 10.3816|    6.47 GB|27,580,719|28.7|0.8508|
|drct_l  3x bf16                    |    0.10| 10.3707|    6.42 GB|27,617,647|31.14|0.9004|
|drct_l  2x bf16                    |    0.09| 10.5954|    6.39 GB|27,433,007|35.17|0.9516|
|drct_l  1x bf16                    |    0.10| 10.3413|    6.37 GB|27,285,295|-|-|

### drct_xl
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|drct_xl  4x bf16                   |    0.08| 12.1872|    6.52 GB|32,061,099|-|-|
|drct_xl  3x bf16                   |    0.08| 12.6175|    6.47 GB|32,098,027|-|-|
|drct_xl  2x bf16                   |    0.08| 12.5456|    6.43 GB|31,913,387|-|-|
|drct_xl  1x bf16                   |    0.08| 12.0688|    6.41 GB|31,765,675|-|-|

### eimn_a
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|eimn_a  4x fp16                    |    8.30|  0.1205|    0.92 GB|   880,870|26.68|0.8027|
|eimn_a  3x fp16                    |    8.33|  0.1200|    0.89 GB|   868,753|28.87|0.866|
|eimn_a  2x fp16                    |    8.32|  0.1202|    0.87 GB|   860,098|33.15|0.9373|
|eimn_a  1x fp16                    |    8.39|  0.1192|    0.86 GB|   854,905|-|-|

### eimn_l
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|eimn_l  4x fp16                    |    7.28|  0.1374|    0.92 GB| 1,002,496|26.88|0.8084|
|eimn_l  3x fp16                    |    7.27|  0.1376|    0.89 GB|   990,379|29.05|0.8698|
|eimn_l  2x fp16                    |    7.27|  0.1376|    0.88 GB|   981,724|33.23|0.9381|
|eimn_l  1x fp16                    |    7.35|  0.1361|    0.87 GB|   976,531|-|-|

### esrgan
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|esrgan  4x fp16                    |    3.14|  0.3187|    3.68 GB|16,697,987|27.03|0.8153|
|esrgan  3x fp16                    |    3.34|  0.2996|    2.12 GB|16,661,059|-|-|
|esrgan  2x fp16                    |   17.71|  0.0565|    1.00 GB|16,703,171|-|-|
|esrgan  1x fp16                    |   39.68|  0.0252|    0.34 GB|16,723,907|-|-|

### esrgan_lite
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|esrgan_lite  4x fp16               |    8.42|  0.1187|    1.29 GB| 5,021,155|-|-|
|esrgan_lite  3x fp16               |    9.12|  0.1096|    0.75 GB| 5,011,907|-|-|
|esrgan_lite  2x fp16               |   45.38|  0.0220|    0.36 GB| 5,023,747|-|-|
|esrgan_lite  1x fp16               |   76.92|  0.0130|    0.16 GB| 5,034,115|-|-|

### hat_l
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_l  4x bf16                     |    0.29|  3.4915|   10.46 GB|40,846,575|28.6|0.8498|
|hat_l  3x bf16                     |    0.29|  3.4808|   10.42 GB|40,883,503|30.92|0.8981|
|hat_l  2x bf16                     |    0.29|  3.4886|   10.38 GB|40,698,863|35.09|0.9513|
|hat_l  1x bf16                     |    0.29|  3.4422|   10.36 GB|40,551,151|-|-|

### hat_m
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_m  4x bf16                     |    0.55|  1.8317|   10.35 GB|20,772,507|27.97|0.8368|
|hat_m  3x bf16                     |    0.55|  1.8194|   10.30 GB|20,809,435|30.23|0.8896|
|hat_m  2x bf16                     |    0.55|  1.8266|   10.27 GB|20,624,795|34.45|0.9466|
|hat_m  1x bf16                     |    0.56|  1.7931|   10.25 GB|20,477,083|-|-|

### hat_s
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hat_s  4x bf16                     |    0.63|  1.5971|    9.91 GB| 9,621,183|27.87|0.8346|
|hat_s  3x bf16                     |    0.63|  1.5751|    9.86 GB| 9,658,111|30.15|0.8879|
|hat_s  2x bf16                     |    0.63|  1.5906|    9.83 GB| 9,473,471|34.31|0.9459|
|hat_s  1x bf16                     |    0.64|  1.5572|    9.80 GB| 9,325,759|-|-|

### hit_sir
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_sir  4x bf16                   |    5.25|  0.1904|    1.37 GB|   791,540|26.71|0.8045|
|hit_sir  3x bf16                   |    5.27|  0.1898|    1.33 GB|   780,179|28.93|0.8673|
|hit_sir  2x bf16                   |    5.26|  0.1900|    1.31 GB|   772,064|33.02|0.9365|
|hit_sir  1x bf16                   |    5.31|  0.1884|    1.29 GB|   767,195|-|-|

### hit_sng
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_sng  4x bf16                   |    4.08|  0.2448|    1.40 GB| 1,032,060|26.75|0.8053|
|hit_sng  3x bf16                   |    4.10|  0.2442|    1.35 GB| 1,020,699|28.91|0.8671|
|hit_sng  2x bf16                   |    4.09|  0.2444|    1.32 GB| 1,012,584|33.01|0.936|
|hit_sng  1x bf16                   |    4.13|  0.2420|    1.30 GB| 1,007,715|-|-|

### hit_srf
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|hit_srf  4x bf16                   |    4.23|  0.2366|    1.40 GB|   866,420|26.8|0.8069|
|hit_srf  3x bf16                   |    4.22|  0.2372|    1.35 GB|   855,059|28.99|0.8687|
|hit_srf  2x bf16                   |    4.22|  0.2368|    1.32 GB|   846,944|33.13|0.9372|
|hit_srf  1x bf16                   |    4.25|  0.2353|    1.29 GB|   842,075|-|-|

### lmlt_base
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_base  4x fp16                 |   15.06|  0.0664|    0.69 GB|   671,808|26.44|0.7949|
|lmlt_base  3x fp16                 |   15.15|  0.0660|    0.65 GB|   660,447|28.48|0.8581|
|lmlt_base  2x fp16                 |   15.06|  0.0664|    0.63 GB|   652,332|32.52|0.9316|
|lmlt_base  1x fp16                 |   15.20|  0.0658|    0.61 GB|   647,463|-|-|

### lmlt_large
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_large  4x fp16                |   10.29|  0.0972|    0.90 GB| 1,295,328|26.63|0.8001|
|lmlt_large  3x fp16                |   10.31|  0.0970|    0.88 GB| 1,279,431|28.72|0.8628|
|lmlt_large  2x fp16                |   10.33|  0.0968|    0.86 GB| 1,268,076|32.75|0.9336|
|lmlt_large  1x fp16                |   10.39|  0.0962|    0.85 GB| 1,261,263|-|-|

### lmlt_tiny
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|lmlt_tiny  4x fp16                 |   28.63|  0.0349|    0.40 GB|   251,040|26.08|0.7838|
|lmlt_tiny  3x fp16                 |   28.74|  0.0348|    0.38 GB|   244,215|28.1|0.8503|
|lmlt_tiny  2x fp16                 |   28.57|  0.0350|    0.36 GB|   239,340|32.04|0.9273|
|lmlt_tiny  1x fp16                 |   29.07|  0.0344|    0.35 GB|   236,415|-|-|

### mosr
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|mosr  4x fp16                      |    9.22|  0.1084|    0.53 GB| 4,287,600|-|-|
|mosr  3x fp16                      |    9.24|  0.1082|    0.51 GB| 4,275,483|-|-|
|mosr  2x fp16                      |    9.26|  0.1080|    0.49 GB| 4,266,828|-|-|
|mosr  1x fp16                      |    9.29|  0.1076|    0.48 GB| 4,261,635|-|-|

### mosr_t
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|mosr_t  4x fp16                    |   53.61|  0.0187|    0.40 GB|   609,888|-|-|
|mosr_t  3x fp16                    |   53.14|  0.0188|    0.38 GB|   600,795|-|-|
|mosr_t  2x fp16                    |   53.19|  0.0188|    0.36 GB|   594,300|-|-|
|mosr_t  1x fp16                    |   54.35|  0.0184|    0.35 GB|   590,403|-|-|

### omnisr
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|omnisr  4x fp16                    |    7.74|  0.1292|    1.24 GB|   805,376|26.95|0.8105|
|omnisr  3x fp16                    |    7.75|  0.1291|    1.20 GB|   793,259|29.12|0.8712|
|omnisr  2x fp16                    |    7.78|  0.1286|    1.17 GB|   784,604|33.3|0.9386|
|omnisr  1x fp16                    |    7.82|  0.1279|    1.16 GB|   779,411|-|-|

### plksr
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|plksr  4x fp16                     |   11.93|  0.0838|    0.39 GB| 7,386,096|26.85|0.8097|
|plksr  3x fp16                     |   12.05|  0.0830|    0.36 GB| 7,373,979|29.1|0.8713|
|plksr  2x fp16                     |   12.02|  0.0832|    0.33 GB| 7,365,324|33.36|0.9395|
|plksr  1x fp16                     |   12.02|  0.0832|    0.32 GB| 7,360,131|-|-|

### plksr_tiny
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|plksr_tiny  4x fp16                |   36.87|  0.0271|    0.39 GB| 2,370,544|26.34|0.7942|
|plksr_tiny  3x fp16                |   37.10|  0.0270|    0.34 GB| 2,358,427|28.51|0.8599|
|plksr_tiny  2x fp16                |   37.28|  0.0268|    0.31 GB| 2,349,772|32.58|0.9328|
|plksr_tiny  1x fp16                |   37.53|  0.0266|    0.29 GB| 2,344,579|-|-|

### realcugan
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realcugan  4x fp16                 |   43.99|  0.0227|    1.30 GB| 1,406,812|-|-|
|realcugan  3x fp16                 |   25.07|  0.0399|    2.40 GB| 1,286,326|-|-|
|realcugan  2x fp16                 |   59.40|  0.0168|    1.08 GB| 1,284,598|-|-|
|realcugan  1x                      |-       |-       |-       |-         |-|-|

### realplksr dysample false
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr dysample false 4x fp16   |    7.83|  0.1277|    1.80 GB| 7,402,243|-|-|
|realplksr dysample false 3x fp16   |    8.18|  0.1223|    0.67 GB| 7,380,617|-|-|
|realplksr dysample false 2x fp16   |    8.32|  0.1202|    0.40 GB| 7,369,747|-|-|
|realplksr dysample false 1x fp16   |    8.45|  0.1184|    0.39 GB| 7,363,757|-|-|

### realplksr dysample true
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr dysample true 4x fp16    |    7.81|  0.1280|    1.83 GB| 7,402,243|-|-|
|realplksr dysample true 3x fp16    |    8.17|  0.1224|    0.69 GB| 7,380,617|-|-|
|realplksr dysample true 2x fp16    |    8.33|  0.1200|    0.41 GB| 7,369,747|-|-|
|realplksr dysample true 1x fp16    |    8.42|  0.1188|    0.39 GB| 7,363,757|-|-|

### realplksr pixelshuffle false
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle false 4x fp16|    8.44|  0.1185|    0.47 GB| 7,389,680|-|-|
|realplksr pixelshuffle false 3x fp16|    8.40|  0.1190|    0.43 GB| 7,377,563|-|-|
|realplksr pixelshuffle false 2x fp16|    8.42|  0.1188|    0.41 GB| 7,368,908|-|-|
|realplksr pixelshuffle false 1x fp16|    8.48|  0.1179|    0.39 GB| 7,363,715|-|-|

### realplksr pixelshuffle true
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle true 4x fp16|    8.43|  0.1186|    0.47 GB| 7,389,680|-|-|
|realplksr pixelshuffle true 3x fp16|    8.40|  0.1190|    0.43 GB| 7,377,563|-|-|
|realplksr pixelshuffle true 2x fp16|    8.43|  0.1186|    0.41 GB| 7,368,908|-|-|
|realplksr pixelshuffle true 1x fp16|    8.47|  0.1180|    0.39 GB| 7,363,715|-|-|

### rgt
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt  4x                            |-       |-       |-       |-         |-|-|
|rgt  3x                            |-       |-       |-       |-         |-|-|
|rgt  2x                            |-       |-       |-       |-         |-|-|
|rgt  1x                            |-       |-       |-       |-         |-|-|

### rgt_s
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|rgt_s  4x                          |-       |-       |-       |-         |-|-|
|rgt_s  3x                          |-       |-       |-       |-         |-|-|
|rgt_s  2x                          |-       |-       |-       |-         |-|-|
|rgt_s  1x                          |-       |-       |-       |-         |-|-|

### scunet_aaf6aa
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|scunet_aaf6aa  4x fp16             |    8.46|  0.1182|    4.98 GB|15,207,468|-|-|
|scunet_aaf6aa  3x                  |-       |-       |-       |-         |-|-|
|scunet_aaf6aa  2x fp16             |   11.57|  0.0864|    1.43 GB|15,170,540|-|-|
|scunet_aaf6aa  1x fp16             |   27.16|  0.0368|    0.80 GB| 9,699,756|-|-|

### span
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|span  4x fp16                      |  101.32|  0.0099|    0.63 GB| 2,236,728|26.18|0.7879|
|span  3x fp16                      |   93.52|  0.0107|    0.61 GB| 2,227,635|-|-|
|span  2x fp16                      |  102.03|  0.0098|    0.59 GB| 2,221,140|32.24|0.9294|
|span  1x fp16                      |   84.83|  0.0118|    0.58 GB| 2,217,243|-|-|

### spanplus
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus  4x fp16                  |   52.42|  0.0191|    1.75 GB| 2,228,507|-|-|
|spanplus  3x fp16                  |   67.37|  0.0148|    1.00 GB| 2,223,075|-|-|
|spanplus  2x fp16                  |   74.26|  0.0135|    0.47 GB| 2,219,195|-|-|
|spanplus  1x fp16                  |   83.45|  0.0120|    0.30 GB| 2,216,867|-|-|

### spanplus_s
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_s  4x fp16                |   72.91|  0.0137|    1.29 GB|   687,707|-|-|
|spanplus_s  3x fp16                |   96.00|  0.0104|    0.74 GB|   684,067|-|-|
|spanplus_s  2x fp16                |   75.05|  0.0133|    0.35 GB|   681,467|-|-|
|spanplus_s  1x fp16                |  150.27|  0.0067|    0.20 GB|   679,907|-|-|

### spanplus_st
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_st  4x fp16               |  101.53|  0.0098|    0.35 GB| 2,236,728|-|-|
|spanplus_st  3x fp16               |  103.46|  0.0097|    0.33 GB| 2,227,635|-|-|
|spanplus_st  2x fp16               |   83.75|  0.0119|    0.31 GB| 2,221,140|-|-|
|spanplus_st  1x fp16               |   99.47|  0.0101|    0.30 GB| 2,217,243|-|-|

### spanplus_sts
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|spanplus_sts  4x fp16              |  164.58|  0.0061|    0.25 GB|   693,160|-|-|
|spanplus_sts  3x fp16              |  169.15|  0.0059|    0.23 GB|   687,091|-|-|
|spanplus_sts  2x fp16              |  158.43|  0.0063|    0.21 GB|   682,756|-|-|
|spanplus_sts  1x fp16              |  155.91|  0.0064|    0.20 GB|   680,155|-|-|

### srformer
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|srformer  4x bf16                  |    0.29|  3.4296|    3.68 GB|10,543,503|27.68|0.8311|
|srformer  3x bf16                  |    0.28|  3.5709|    3.64 GB|10,580,431|30.04|0.8865|
|srformer  2x bf16                  |    0.28|  3.5595|    3.61 GB|10,395,791|34.09|0.9449|
|srformer  1x bf16                  |    0.29|  3.4015|    3.60 GB|10,248,079|-|-|

### srformer_light
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|srformer_light  4x bf16            |    1.10|  0.9114|    1.52 GB|   872,748|26.67|0.8032|
|srformer_light  3x bf16            |    1.06|  0.9416|    1.48 GB|   861,387|28.81|0.8655|
|srformer_light  2x bf16            |    1.05|  0.9507|    1.44 GB|   853,272|32.91|0.9353|
|srformer_light  1x bf16            |    1.11|  0.9041|    1.42 GB|   848,403|-|-|

### superultracompact
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|superultracompact  4x fp16         |  755.29|  0.0013|    0.15 GB|    52,968|-|-|
|superultracompact  3x fp16         |  864.68|  0.0012|    0.10 GB|    48,411|-|-|
|superultracompact  2x fp16         |  943.40|  0.0011|    0.08 GB|    45,156|-|-|
|superultracompact  1x fp16         |  946.95|  0.0011|    0.07 GB|    43,203|-|-|

### swinir_l
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_l  4x bf16                  |    0.48|  2.0922|    3.94 GB|28,013,059|-|-|
|swinir_l  3x                       |-       |-       |-       |-         |-|-|
|swinir_l  2x bf16                  |    0.47|  2.1211|    3.52 GB|27,976,131|-|-|
|swinir_l  1x bf16                  |    0.49|  2.0317|    3.52 GB|27,976,131|-|-|

### swinir_m
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_m  4x bf16                  |    0.72|  1.3926|    2.70 GB|11,900,199|27.45|0.8254|
|swinir_m  3x bf16                  |    0.69|  1.4400|    2.63 GB|11,937,127|29.75|0.8826|
|swinir_m  2x bf16                  |    0.70|  1.4210|    2.61 GB|11,752,487|33.81|0.9427|
|swinir_m  1x bf16                  |    0.74|  1.3595|    2.60 GB|11,604,775|-|-|

### swinir_s
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|swinir_s  4x bf16                  |    1.10|  0.9120|    1.61 GB|   929,628|26.47|0.798|
|swinir_s  3x bf16                  |    1.06|  0.9413|    1.56 GB|   918,267|28.66|0.8624|
|swinir_s  2x bf16                  |    1.07|  0.9316|    1.53 GB|   910,152|32.76|0.934|
|swinir_s  1x bf16                  |    1.12|  0.8943|    1.50 GB|   905,283|-|-|

### ultracompact
640x480 channel input, fp16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR|SSIM|
|:-|-:|-:|-:|-:|-:|-:|
|ultracompact  4x fp16              |  250.50|  0.0040|    0.22 GB|   325,488|-|-|
|ultracompact  3x fp16              |  262.33|  0.0038|    0.19 GB|   313,371|-|-|
|ultracompact  2x fp16              |  267.95|  0.0037|    0.18 GB|   304,716|-|-|
|ultracompact  1x fp16              |  275.03|  0.0036|    0.16 GB|   299,523|-|-|
