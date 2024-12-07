All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

PSNR and SSIM scores are a rough measure of quality, higher is better. These scores should not be taken as an absolute that one architecture is better than another. Metrics are calculated using the officially released models optimized on L1 loss, and are trained on either the DF2K or DIV2K training dataset. When comparing scores between architectures, only compare within the same dataset, so only compare DF2K scores with DF2K scores or DIV2K scores with DIV2K scores. DF2K scores are typically higher than DIV2K scores on the same architecture. PSNR and SSIM are calculated on the Y channel of the Urban100 validation dataset, one of the standard research validation sets. 
## By Scale

### 4x scale
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|superultracompact  4x fp16         |  838.87|  0.0012|    0.21 GB|    52,968|-    |-     |-    |-     |
|ultracompact  4x fp16              |  360.66|  0.0028|    0.21 GB|   325,488|-    |-     |-    |-     |
|compact  4x fp16                   |  212.90|  0.0047|    0.21 GB|   621,424|-    |-     |-    |-     |
|spanplus_sts  4x fp16              |  175.02|  0.0057|    0.25 GB|   693,160|-    |-     |-    |-     |
|spanplus_st  4x fp16               |  112.88|  0.0089|    0.35 GB| 2,236,728|-    |-     |-    |-     |
|span  4x fp16                      |  107.95|  0.0093|    0.63 GB| 2,236,728|26.18|0.7879|-    |-     |
|spanplus_s  4x fp16                |   66.83|  0.0150|    1.58 GB|   687,707|-    |-     |-    |-     |
|mosr_t  4x fp16                    |   63.67|  0.0157|    0.39 GB|   609,888|-    |-     |-    |-     |
|realcugan  4x fp16                 |   60.97|  0.0164|    1.01 GB| 1,406,812|-    |-     |-    |-     |
|spanplus  4x fp16                  |   51.60|  0.0194|    2.19 GB| 2,228,507|-    |-     |-    |-     |
|plksr_tiny  4x fp16                |   49.36|  0.0203|    0.32 GB| 2,370,544|26.34|0.7942|26.12|0.7888|
|artcnn  4x fp16                    |   28.99|  0.0345|    0.39 GB| 3,864,048|-    |-     |-    |-     |
|lmlt_tiny  4x fp16                 |   28.29|  0.0353|    0.40 GB|   251,040|26.08|0.7838|-    |-     |
|man_tiny  4x fp16                  |   27.07|  0.0369|    0.45 GB|   150,024|25.84|0.7786|-    |-     |
|plksr  4x fp16                     |   15.77|  0.0634|    0.32 GB| 7,386,096|26.85|0.8097|26.69|0.8054|
|lmlt_base  4x fp16                 |   14.99|  0.0667|    0.69 GB|   671,808|26.44|0.7949|-    |-     |
|cfsr  4x bf16                      |   14.19|  0.0705|    0.51 GB|   306,912|26.21|0.7897|-    |-     |
|esrgan_lite  4x fp16               |   11.94|  0.0838|    1.27 GB| 5,021,155|-    |-     |-    |-     |
|mosr  4x fp16                      |   11.38|  0.0879|    0.51 GB| 4,287,600|-    |-     |-    |-     |
|scunet_aaf6aa  4x fp16             |   10.98|  0.0911|    3.43 GB|15,207,468|-    |-     |-    |-     |
|lmlt_large  4x fp16                |   10.26|  0.0975|    0.90 GB| 1,295,328|26.63|0.8001|-    |-     |
|realplksr pixelshuffle layer_norm=True 4x fp16|    9.95|  0.1005|    0.40 GB| 7,389,680|-    |-     |-    |-     |
|metaflexnet  4x fp16               |    9.60|  0.1042|    1.31 GB|38,053,568|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 4x fp16|    9.05|  0.1105|    2.27 GB| 7,402,243|-    |-     |-    |-     |
|omnisr  4x fp16                    |    7.60|  0.1316|    1.24 GB|   805,376|26.95|0.8105|26.64|0.8018|
|rcan  4x fp16                      |    7.04|  0.1420|    1.43 GB|15,592,379|-    |-     |26.82|0.8087|
|realplksr pixelshuffle layer_norm=False 4x fp16|    6.08|  0.1644|    0.47 GB| 7,389,680|-    |-     |-    |-     |
|eimn_a  4x fp16                    |    6.08|  0.1646|    0.91 GB|   880,870|26.68|0.8027|-    |-     |
|realplksr dysample layer_norm=False 4x fp16|    5.72|  0.1747|    2.24 GB| 7,402,243|-    |-     |-    |-     |
|eimn_l  4x fp16                    |    5.32|  0.1881|    0.94 GB| 1,002,496|26.88|0.8084|-    |-     |
|hit_sir  4x bf16                   |    5.07|  0.1971|    1.37 GB|   791,540|-    |-     |26.71|0.8045|
|esrgan use_pixel_unshuffle=True 4x fp16|    4.51|  0.2216|    2.50 GB|16,697,987|27.03|0.8153|26.73|0.8072|
|esrgan use_pixel_unshuffle=False 4x fp16|    4.51|  0.2218|    2.50 GB|16,697,987|27.03|0.8153|26.73|0.8072|
|man_light  4x fp16                 |    4.39|  0.2278|    0.56 GB|   842,892|26.70|0.8052|-    |-     |
|hit_srf  4x bf16                   |    4.15|  0.2407|    1.40 GB|   866,420|-    |-     |26.80|0.8069|
|hit_sng  4x bf16                   |    3.89|  0.2571|    1.40 GB| 1,032,060|-    |-     |26.75|0.8053|
|camixersr  4x bf16                 |    3.78|  0.2645|    1.19 GB|   765,322|-    |0.8012|26.63|-     |
|flexnet  4x fp16                   |    3.36|  0.2976|    1.33 GB| 3,045,136|-    |-     |-    |-     |
|atd_light  4x bf16                 |    1.26|  0.7932|    3.36 GB|   768,792|26.97|0.8107|-    |-     |
|swinir_s  4x bf16                  |    1.08|  0.9258|    1.61 GB|   929,628|26.47|0.7980|-    |-     |
|srformer_light  4x bf16            |    1.01|  0.9882|    1.52 GB|   872,748|26.67|0.8032|-    |-     |
|swin2sr_s  4x bf16                 |    0.95|  1.0517|    1.51 GB| 1,024,824|-    |-     |-    |-     |
|man  4x fp16                       |    0.86|  1.1607|    1.56 GB| 8,712,612|27.26|0.8197|-    |-     |
|swinir_m  4x bf16                  |    0.71|  1.4041|    2.70 GB|11,900,199|27.45|0.8254|-    |-     |
|hat_s  4x bf16                     |    0.66|  1.5129|    9.91 GB| 9,621,183|27.87|0.8346|-    |-     |
|dat_light  4x bf16                 |    0.64|  1.5737|    2.77 GB|   572,766|26.64|0.8033|-    |-     |
|swin2sr_m  4x bf16                 |    0.62|  1.6228|    2.56 GB|12,239,283|27.51|0.8271|-    |-     |
|hat_m  4x bf16                     |    0.58|  1.7290|   10.35 GB|20,772,507|27.97|0.8368|-    |-     |
|dat_s  4x bf16                     |    0.52|  1.9124|    2.90 GB|11,212,131|27.68|0.8300|-    |-     |
|swinir_l  4x bf16                  |    0.47|  2.1205|    3.61 GB|28,013,059|-    |-     |-    |-     |
|swin2sr_l  4x bf16                 |    0.41|  2.4517|    3.43 GB|28,785,859|-    |-     |-    |-     |
|atd  4x bf16                       |    0.37|  2.7163|    6.42 GB|20,260,929|28.22|0.8414|-    |-     |
|hat_l  4x bf16                     |    0.31|  3.2575|   10.47 GB|40,846,575|28.60|0.8498|-    |-     |
|srformer  4x bf16                  |    0.29|  3.4739|    3.68 GB|10,543,503|27.68|0.8311|-    |-     |
|dat_2  4x bf16                     |    0.28|  3.5591|    3.97 GB|11,212,131|27.86|0.8341|-    |-     |
|dat  4x bf16                       |    0.28|  3.6361|    4.00 GB|14,802,051|27.87|0.8343|-    |-     |
|drct  4x bf16                      |    0.19|  5.3507|    6.33 GB|14,139,579|28.06|0.8378|-    |-     |
|drct_l  4x bf16                    |    0.09| 10.6944|    6.47 GB|27,580,719|28.70|0.8508|-    |-     |
|drct_xl  4x bf16                   |    0.08| 12.4896|    6.51 GB|32,061,099|-    |-     |-    |-     |
|rgt  4x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt_s  4x bf16                     |-       |-       |-       |-         |-|-|-||
|tscunet  4x fp16                   |-       |-       |-       |-         |-|-|-||

### 3x scale
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|superultracompact  3x fp16         | 1076.28|  0.0009|    0.12 GB|    48,411|-    |-     |-    |-     |
|ultracompact  3x fp16              |  395.01|  0.0025|    0.13 GB|   313,371|-    |-     |-    |-     |
|compact  3x fp16                   |  224.23|  0.0045|    0.13 GB|   609,307|-    |-     |-    |-     |
|spanplus_sts  3x fp16              |  178.94|  0.0056|    0.23 GB|   687,091|-    |-     |-    |-     |
|spanplus_st  3x fp16               |  114.76|  0.0087|    0.33 GB| 2,227,635|-    |-     |-    |-     |
|span  3x fp16                      |  109.90|  0.0091|    0.61 GB| 2,227,635|-    |-     |-    |-     |
|spanplus_s  3x fp16                |   95.46|  0.0105|    0.90 GB|   684,067|-    |-     |-    |-     |
|spanplus  3x fp16                  |   68.09|  0.0147|    1.24 GB| 2,223,075|-    |-     |-    |-     |
|mosr_t  3x fp16                    |   64.63|  0.0155|    0.36 GB|   600,795|-    |-     |-    |-     |
|plksr_tiny  3x fp16                |   50.29|  0.0199|    0.27 GB| 2,358,427|28.51|0.8599|28.35|0.8571|
|realcugan  3x fp16                 |   34.27|  0.0292|    1.74 GB| 1,286,326|-    |-     |-    |-     |
|artcnn  3x fp16                    |   30.25|  0.0331|    0.35 GB| 3,845,883|-    |-     |-    |-     |
|lmlt_tiny  3x fp16                 |   28.42|  0.0352|    0.38 GB|   244,215|28.10|0.8503|-    |-     |
|man_tiny  3x fp16                  |   27.47|  0.0364|    0.43 GB|   140,931|-    |-     |-    |-     |
|plksr  3x fp16                     |   15.74|  0.0635|    0.28 GB| 7,373,979|29.10|0.8713|28.86|0.8666|
|lmlt_base  3x fp16                 |   15.01|  0.0666|    0.65 GB|   660,447|28.48|0.8581|-    |-     |
|cfsr  3x bf16                      |   14.21|  0.0704|    0.47 GB|   297,819|28.29|0.8553|-    |-     |
|esrgan_lite  3x fp16               |   12.88|  0.0777|    0.73 GB| 5,011,907|-    |-     |-    |-     |
|mosr  3x fp16                      |   11.40|  0.0877|    0.49 GB| 4,275,483|-    |-     |-    |-     |
|lmlt_large  3x fp16                |   10.28|  0.0973|    0.88 GB| 1,279,431|28.72|0.8628|-    |-     |
|realplksr pixelshuffle layer_norm=True 3x fp16|   10.05|  0.0995|    0.36 GB| 7,377,563|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 3x fp16|    9.71|  0.1030|    0.83 GB| 7,380,617|-    |-     |-    |-     |
|metaflexnet  3x fp16               |    9.61|  0.1040|    1.29 GB|38,035,403|-    |-     |-    |-     |
|omnisr  3x fp16                    |    7.60|  0.1316|    1.20 GB|   793,259|29.12|0.8712|28.84|0.8656|
|rcan  3x fp16                      |    7.55|  0.1324|    0.88 GB|15,629,307|-    |-     |29.09|0.8702|
|realplksr pixelshuffle layer_norm=False 3x fp16|    6.10|  0.1639|    0.43 GB| 7,377,563|-    |-     |-    |-     |
|eimn_a  3x fp16                    |    6.07|  0.1646|    0.89 GB|   868,753|28.87|0.8660|-    |-     |
|realplksr dysample layer_norm=False 3x fp16|    5.95|  0.1681|    0.81 GB| 7,380,617|-    |-     |-    |-     |
|eimn_l  3x fp16                    |    5.33|  0.1876|    0.91 GB|   990,379|29.05|0.8698|-    |-     |
|hit_sir  3x bf16                   |    5.10|  0.1960|    1.34 GB|   780,179|-    |-     |28.93|0.8673|
|esrgan use_pixel_unshuffle=True 3x fp16|    4.85|  0.2063|    1.46 GB|16,661,059|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=False 3x fp16|    4.82|  0.2077|    1.46 GB|16,661,059|-    |-     |-    |-     |
|man_light  3x fp16                 |    4.39|  0.2276|    0.53 GB|   831,531|-    |-     |-    |-     |
|hit_srf  3x bf16                   |    4.17|  0.2396|    1.35 GB|   855,059|-    |-     |28.99|0.8687|
|hit_sng  3x bf16                   |    3.91|  0.2556|    1.35 GB| 1,020,699|-    |-     |28.91|0.8671|
|camixersr  3x bf16                 |    3.87|  0.2581|    1.14 GB|   753,961|-    |-     |-    |-     |
|flexnet  3x fp16                   |    3.36|  0.2973|    1.31 GB| 3,020,923|-    |-     |-    |-     |
|atd_light  3x bf16                 |    1.27|  0.7872|    3.31 GB|   759,699|29.17|0.8709|-    |-     |
|swinir_s  3x bf16                  |    1.08|  0.9261|    1.56 GB|   918,267|28.66|0.8624|-    |-     |
|srformer_light  3x bf16            |    1.06|  0.9402|    1.48 GB|   861,387|28.81|0.8655|-    |-     |
|swin2sr_s  3x bf16                 |    1.02|  0.9775|    1.46 GB| 1,013,463|-    |-     |-    |-     |
|man  3x fp16                       |    0.86|  1.1608|    1.54 GB| 8,678,571|29.52|0.8782|-    |-     |
|swinir_m  3x bf16                  |    0.72|  1.3885|    2.63 GB|11,937,127|29.75|0.8826|-    |-     |
|hat_s  3x bf16                     |    0.67|  1.4947|    9.86 GB| 9,658,111|30.15|0.8879|-    |-     |
|dat_light  3x bf16                 |    0.64|  1.5557|    2.72 GB|   561,405|28.89|0.8666|-    |-     |
|swin2sr_m  3x bf16                 |    0.63|  1.5762|    2.52 GB|12,276,211|-    |-     |-    |-     |
|hat_m  3x bf16                     |    0.59|  1.7048|   10.30 GB|20,809,435|30.23|0.8896|-    |-     |
|dat_s  3x bf16                     |    0.58|  1.7248|    2.85 GB|11,249,059|29.98|0.8846|-    |-     |
|atd  3x bf16                       |    0.37|  2.6948|    6.43 GB|20,297,857|30.52|0.8924|-    |-     |
|hat_l  3x bf16                     |    0.31|  3.2370|   10.42 GB|40,883,503|30.92|0.8981|-    |-     |
|srformer  3x bf16                  |    0.29|  3.4454|    3.64 GB|10,580,431|30.04|0.8865|-    |-     |
|dat  3x bf16                       |    0.29|  3.4738|    3.95 GB|14,838,979|30.18|0.8886|-    |-     |
|dat_2  3x bf16                     |    0.28|  3.5216|    3.93 GB|11,249,059|30.13|0.8878|-    |-     |
|drct  3x bf16                      |    0.19|  5.3548|    6.29 GB|14,176,507|30.34|0.8910|-    |-     |
|drct_l  3x bf16                    |    0.09| 10.6907|    6.42 GB|27,617,647|31.14|0.9004|-    |-     |
|drct_xl  3x bf16                   |    0.08| 12.3947|    6.47 GB|32,098,027|-    |-     |-    |-     |
|rgt  3x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt_s  3x bf16                     |-       |-       |-       |-         |-|-|-||
|swin2sr_l  3x bf16                 |-       |-       |-       |-         |-|-|-||
|swinir_l  3x bf16                  |-       |-       |-       |-         |-|-|-||
|scunet_aaf6aa  3x fp16             |-       |-       |-       |-         |-|-|-||
|tscunet  3x fp16                   |-       |-       |-       |-         |-|-|-||

### 2x scale
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|superultracompact  2x fp16         | 1295.61|  0.0008|    0.06 GB|    45,156|-    |-     |-    |-     |
|ultracompact  2x fp16              |  430.14|  0.0023|    0.10 GB|   304,716|-    |-     |-    |-     |
|compact  2x fp16                   |  232.26|  0.0043|    0.10 GB|   600,652|-    |-     |-    |-     |
|spanplus_sts  2x fp16              |  181.31|  0.0055|    0.21 GB|   682,756|-    |-     |-    |-     |
|spanplus_s  2x fp16                |  131.36|  0.0076|    0.42 GB|   681,467|-    |-     |-    |-     |
|spanplus_st  2x fp16               |  117.93|  0.0085|    0.31 GB| 2,221,140|-    |-     |-    |-     |
|span  2x fp16                      |  113.05|  0.0088|    0.59 GB| 2,221,140|32.24|0.9294|-    |-     |
|spanplus  2x fp16                  |   89.46|  0.0112|    0.58 GB| 2,219,195|-    |-     |-    |-     |
|realcugan  2x fp16                 |   81.23|  0.0123|    0.79 GB| 1,284,598|-    |-     |-    |-     |
|mosr_t  2x fp16                    |   65.09|  0.0154|    0.34 GB|   594,300|-    |-     |-    |-     |
|esrgan_lite  2x fp16               |   57.17|  0.0175|    0.35 GB| 5,023,747|-    |-     |-    |-     |
|plksr_tiny  2x fp16                |   50.54|  0.0198|    0.24 GB| 2,349,772|32.58|0.9328|32.43|0.9314|
|lmlt_tiny  2x fp16                 |   28.71|  0.0348|    0.36 GB|   239,340|32.04|0.9273|-    |-     |
|artcnn  2x fp16                    |   28.31|  0.0353|    0.33 GB| 3,832,908|-    |-     |-    |-     |
|man_tiny  2x fp16                  |   27.44|  0.0364|    0.41 GB|   134,436|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=True 2x fp16|   22.81|  0.0438|    0.71 GB|16,703,171|-    |-     |-    |-     |
|plksr  2x fp16                     |   15.83|  0.0632|    0.26 GB| 7,365,324|33.36|0.9395|32.99|0.9365|
|lmlt_base  2x fp16                 |   15.14|  0.0661|    0.63 GB|   652,332|32.52|0.9316|-    |-     |
|cfsr  2x bf16                      |   14.23|  0.0703|    0.45 GB|   291,324|32.28|0.9300|-    |-     |
|scunet_aaf6aa  2x fp16             |   14.18|  0.0705|    1.04 GB|15,170,540|-    |-     |-    |-     |
|mosr  2x fp16                      |   11.41|  0.0876|    0.47 GB| 4,266,828|-    |-     |-    |-     |
|lmlt_large  2x fp16                |   10.36|  0.0965|    0.86 GB| 1,268,076|32.75|0.9336|-    |-     |
|realplksr pixelshuffle layer_norm=True 2x fp16|   10.08|  0.0992|    0.34 GB| 7,368,908|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 2x fp16|    9.94|  0.1006|    0.33 GB| 7,369,747|-    |-     |-    |-     |
|metaflexnet  2x fp16               |    9.67|  0.1034|    1.27 GB|38,022,428|-    |-     |-    |-     |
|rcan  2x fp16                      |    7.77|  0.1288|    0.49 GB|15,444,667|-    |-     |33.34|0.9384|
|omnisr  2x fp16                    |    7.61|  0.1315|    1.18 GB|   784,604|33.30|0.9386|33.05|0.9363|
|eimn_a  2x fp16                    |    6.11|  0.1636|    0.87 GB|   860,098|33.15|0.9373|-    |-     |
|realplksr pixelshuffle layer_norm=False 2x fp16|    6.09|  0.1642|    0.41 GB| 7,368,908|-    |-     |-    |-     |
|realplksr dysample layer_norm=False 2x fp16|    6.06|  0.1651|    0.40 GB| 7,369,747|-    |-     |-    |-     |
|hit_sir  2x bf16                   |    5.13|  0.1948|    1.31 GB|   772,064|-    |-     |33.02|0.9365|
|esrgan use_pixel_unshuffle=False 2x fp16|    4.97|  0.2013|    0.70 GB|16,661,059|-    |-     |-    |-     |
|eimn_l  2x fp16                    |    4.55|  0.2198|    0.88 GB|   981,724|33.23|0.9381|-    |-     |
|man_light  2x fp16                 |    4.40|  0.2275|    0.51 GB|   823,416|-    |-     |-    |-     |
|hit_srf  2x bf16                   |    4.20|  0.2382|    1.32 GB|   846,944|-    |-     |33.13|0.9372|
|hit_sng  2x bf16                   |    3.94|  0.2540|    1.32 GB| 1,012,584|-    |-     |33.01|0.9360|
|camixersr  2x bf16                 |    3.88|  0.2578|    1.15 GB|   745,846|-    |-     |-    |-     |
|flexnet  2x fp16                   |    3.39|  0.2947|    1.29 GB| 3,003,628|-    |-     |-    |-     |
|atd_light  2x bf16                 |    1.27|  0.7882|    3.28 GB|   753,204|33.27|0.9375|-    |-     |
|swinir_s  2x bf16                  |    1.09|  0.9213|    1.53 GB|   910,152|32.76|0.9340|-    |-     |
|srformer_light  2x bf16            |    1.06|  0.9410|    1.44 GB|   853,272|32.91|0.9353|-    |-     |
|swin2sr_s  2x bf16                 |    1.04|  0.9614|    1.42 GB| 1,005,348|32.85|0.9349|-    |-     |
|man  2x fp16                       |    0.85|  1.1804|    1.52 GB| 8,654,256|33.73|0.9422|-    |-     |
|swinir_m  2x bf16                  |    0.72|  1.3886|    2.62 GB|11,752,487|33.81|0.9427|-    |-     |
|hat_s  2x bf16                     |    0.67|  1.4978|    9.83 GB| 9,473,471|34.31|0.9459|-    |-     |
|swin2sr_m  2x bf16                 |    0.63|  1.5913|    2.48 GB|12,091,571|33.89|0.9431|-    |-     |
|dat_light  2x bf16                 |    0.63|  1.5928|    2.68 GB|   553,290|32.89|0.9346|-    |-     |
|hat_m  2x bf16                     |    0.58|  1.7117|   10.27 GB|20,624,795|34.45|0.9466|-    |-     |
|dat_s  2x bf16                     |    0.58|  1.7347|    2.82 GB|11,064,419|34.12|0.9444|-    |-     |
|swinir_l  2x bf16                  |    0.48|  2.0876|    3.53 GB|27,976,131|-    |-     |-    |-     |
|atd  2x bf16                       |    0.37|  2.6848|    6.40 GB|20,113,217|34.73|0.9476|-    |-     |
|hat_l  2x bf16                     |    0.31|  3.2445|   10.38 GB|40,698,863|35.09|0.9513|-    |-     |
|srformer  2x bf16                  |    0.29|  3.4356|    3.61 GB|10,395,791|34.09|0.9449|-    |-     |
|dat_2  2x bf16                     |    0.28|  3.5155|    3.89 GB|11,064,419|34.31|0.9457|-    |-     |
|dat  2x bf16                       |    0.28|  3.5183|    3.91 GB|14,654,339|34.37|0.9458|-    |-     |
|drct  2x bf16                      |    0.19|  5.2967|    6.25 GB|13,991,867|34.54|0.9474|-    |-     |
|drct_l  2x bf16                    |    0.09| 10.5809|    6.39 GB|27,433,007|35.17|0.9516|-    |-     |
|drct_xl  2x bf16                   |    0.08| 12.4350|    6.43 GB|31,913,387|-    |-     |-    |-     |
|rgt  2x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt_s  2x bf16                     |-       |-       |-       |-         |-|-|-||
|swin2sr_l  2x bf16                 |-       |-       |-       |-         |-|-|-||
|tscunet  2x fp16                   |-       |-       |-       |-         |-|-|-||

### 1x scale
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|superultracompact  1x fp16         | 1311.01|  0.0008|    0.04 GB|    43,203|-    |-     |-    |-     |
|ultracompact  1x fp16              |  437.78|  0.0023|    0.09 GB|   299,523|-    |-     |-    |-     |
|compact  1x fp16                   |  233.17|  0.0043|    0.09 GB|   595,459|-    |-     |-    |-     |
|spanplus_sts  1x fp16              |  163.29|  0.0061|    0.20 GB|   680,155|-    |-     |-    |-     |
|spanplus_st  1x fp16               |  106.70|  0.0094|    0.30 GB| 2,217,243|-    |-     |-    |-     |
|span  1x fp16                      |  103.50|  0.0097|    0.58 GB| 2,217,243|-    |-     |-    |-     |
|spanplus_s  1x fp16                |  100.99|  0.0099|    0.20 GB|   679,907|-    |-     |-    |-     |
|esrgan_lite  1x fp16               |   94.89|  0.0105|    0.12 GB| 5,034,115|-    |-     |-    |-     |
|spanplus  1x fp16                  |   94.02|  0.0106|    0.30 GB| 2,216,867|-    |-     |-    |-     |
|mosr_t  1x fp16                    |   64.53|  0.0155|    0.33 GB|   590,403|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=True 1x fp16|   60.81|  0.0164|    0.26 GB|16,723,907|-    |-     |-    |-     |
|plksr_tiny  1x fp16                |   50.52|  0.0198|    0.22 GB| 2,344,579|-    |-     |-    |-     |
|lmlt_tiny  1x fp16                 |   28.79|  0.0347|    0.35 GB|   236,415|-    |-     |-    |-     |
|scunet_aaf6aa  1x fp16             |   28.40|  0.0352|    0.80 GB| 9,699,756|-    |-     |-    |-     |
|man_tiny  1x fp16                  |   27.42|  0.0365|    0.40 GB|   130,539|-    |-     |-    |-     |
|artcnn  1x fp16                    |   27.08|  0.0369|    0.31 GB| 3,825,123|-    |-     |-    |-     |
|plksr  1x fp16                     |   15.84|  0.0631|    0.24 GB| 7,360,131|-    |-     |-    |-     |
|lmlt_base  1x fp16                 |   15.05|  0.0665|    0.61 GB|   647,463|-    |-     |-    |-     |
|cfsr  1x bf16                      |   14.28|  0.0700|    0.43 GB|   287,427|-    |-     |-    |-     |
|mosr  1x fp16                      |   11.38|  0.0879|    0.46 GB| 4,261,635|-    |-     |-    |-     |
|lmlt_large  1x fp16                |   10.25|  0.0976|    0.85 GB| 1,261,263|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=True 1x fp16|   10.09|  0.0991|    0.32 GB| 7,363,715|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 1x fp16|   10.01|  0.0999|    0.32 GB| 7,363,757|-    |-     |-    |-     |
|metaflexnet  1x fp16               |    9.54|  0.1048|    1.26 GB|38,014,643|-    |-     |-    |-     |
|rcan  1x fp16                      |    7.91|  0.1265|    0.29 GB|15,296,955|-    |-     |-    |-     |
|omnisr  1x fp16                    |    7.62|  0.1312|    1.16 GB|   779,411|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=False 1x fp16|    6.11|  0.1636|    0.39 GB| 7,363,715|-    |-     |-    |-     |
|realplksr dysample layer_norm=False 1x fp16|    6.10|  0.1639|    0.39 GB| 7,363,757|-    |-     |-    |-     |
|eimn_a  1x fp16                    |    6.09|  0.1642|    0.86 GB|   854,905|-    |-     |-    |-     |
|eimn_l  1x fp16                    |    5.32|  0.1879|    0.86 GB|   976,531|-    |-     |-    |-     |
|hit_sir  1x bf16                   |    5.10|  0.1962|    1.29 GB|   767,195|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=False 1x fp16|    5.02|  0.1990|    0.44 GB|16,624,131|-    |-     |-    |-     |
|man_light  1x fp16                 |    4.41|  0.2270|    0.50 GB|   818,547|-    |-     |-    |-     |
|hit_srf  1x bf16                   |    4.13|  0.2419|    1.29 GB|   842,075|-    |-     |-    |-     |
|hit_sng  1x bf16                   |    3.86|  0.2587|    1.30 GB| 1,007,715|-    |-     |-    |-     |
|camixersr  1x bf16                 |    3.86|  0.2589|    1.11 GB|   740,977|-    |-     |-    |-     |
|flexnet  1x fp16                   |    3.37|  0.2969|    1.28 GB| 2,993,251|-    |-     |-    |-     |
|atd_light  1x bf16                 |    1.27|  0.7872|    3.26 GB|   749,307|-    |-     |-    |-     |
|swinir_s  1x bf16                  |    1.07|  0.9328|    1.50 GB|   905,283|-    |-     |-    |-     |
|srformer_light  1x bf16            |    1.07|  0.9342|    1.42 GB|   848,403|-    |-     |-    |-     |
|swin2sr_s  1x bf16                 |    1.03|  0.9698|    1.40 GB| 1,000,479|-    |-     |-    |-     |
|man  1x fp16                       |    0.86|  1.1600|    1.51 GB| 8,639,667|-    |-     |-    |-     |
|swinir_m  1x bf16                  |    0.71|  1.4055|    2.60 GB|11,604,775|-    |-     |-    |-     |
|hat_s  1x bf16                     |    0.67|  1.4847|    9.80 GB| 9,325,759|-    |-     |-    |-     |
|swin2sr_m  1x bf16                 |    0.64|  1.5707|    2.46 GB|11,943,859|-    |-     |-    |-     |
|dat_light  1x bf16                 |    0.63|  1.5792|    2.66 GB|   548,421|-    |-     |-    |-     |
|hat_m  1x bf16                     |    0.59|  1.6950|   10.25 GB|20,477,083|-    |-     |-    |-     |
|dat_s  1x bf16                     |    0.58|  1.7285|    2.80 GB|10,916,707|-    |-     |-    |-     |
|swinir_l  1x bf16                  |    0.48|  2.1042|    3.52 GB|27,976,131|-    |-     |-    |-     |
|atd  1x bf16                       |    0.37|  2.6951|    6.38 GB|19,965,505|-    |-     |-    |-     |
|hat_l  1x bf16                     |    0.31|  3.2257|   10.36 GB|40,551,151|-    |-     |-    |-     |
|srformer  1x bf16                  |    0.29|  3.4595|    3.60 GB|10,248,079|-    |-     |-    |-     |
|dat_2  1x bf16                     |    0.28|  3.5109|    3.87 GB|10,916,707|-    |-     |-    |-     |
|dat  1x bf16                       |    0.28|  3.5470|    3.89 GB|14,506,627|-    |-     |-    |-     |
|drct  1x bf16                      |    0.19|  5.3284|    6.23 GB|13,844,155|-    |-     |-    |-     |
|drct_l  1x bf16                    |    0.09| 10.6220|    6.36 GB|27,285,295|-    |-     |-    |-     |
|drct_xl  1x bf16                   |    0.08| 12.3722|    6.41 GB|31,765,675|-    |-     |-    |-     |
|realcugan  1x fp16                 |-       |-       |-       |-         |-|-|-||
|rgt  1x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt_s  1x bf16                     |-       |-       |-       |-         |-|-|-||
|swin2sr_l  1x bf16                 |-       |-       |-       |-         |-|-|-||
|tscunet  1x fp16                   |-       |-       |-       |-         |-|-|-||

## By Architecture

### artcnn
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|artcnn  4x fp16                    |   28.99|  0.0345|    0.39 GB| 3,864,048|-    |-     |-    |-     |
|artcnn  3x fp16                    |   30.25|  0.0331|    0.35 GB| 3,845,883|-    |-     |-    |-     |
|artcnn  2x fp16                    |   28.31|  0.0353|    0.33 GB| 3,832,908|-    |-     |-    |-     |
|artcnn  1x fp16                    |   27.08|  0.0369|    0.31 GB| 3,825,123|-    |-     |-    |-     |

### atd
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|atd  4x bf16                       |    0.37|  2.7163|    6.42 GB|20,260,929|28.22|0.8414|-    |-     |
|atd  3x bf16                       |    0.37|  2.6948|    6.43 GB|20,297,857|30.52|0.8924|-    |-     |
|atd  2x bf16                       |    0.37|  2.6848|    6.40 GB|20,113,217|34.73|0.9476|-    |-     |
|atd  1x bf16                       |    0.37|  2.6951|    6.38 GB|19,965,505|-    |-     |-    |-     |

### atd_light
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|atd_light  4x bf16                 |    1.26|  0.7932|    3.36 GB|   768,792|26.97|0.8107|-    |-     |
|atd_light  3x bf16                 |    1.27|  0.7872|    3.31 GB|   759,699|29.17|0.8709|-    |-     |
|atd_light  2x bf16                 |    1.27|  0.7882|    3.28 GB|   753,204|33.27|0.9375|-    |-     |
|atd_light  1x bf16                 |    1.27|  0.7872|    3.26 GB|   749,307|-    |-     |-    |-     |

### camixersr
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|camixersr  4x bf16                 |    3.78|  0.2645|    1.19 GB|   765,322|-    |0.8012|26.63|-     |
|camixersr  3x bf16                 |    3.87|  0.2581|    1.14 GB|   753,961|-    |-     |-    |-     |
|camixersr  2x bf16                 |    3.88|  0.2578|    1.15 GB|   745,846|-    |-     |-    |-     |
|camixersr  1x bf16                 |    3.86|  0.2589|    1.11 GB|   740,977|-    |-     |-    |-     |

### cfsr
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|cfsr  4x bf16                      |   14.19|  0.0705|    0.51 GB|   306,912|26.21|0.7897|-    |-     |
|cfsr  3x bf16                      |   14.21|  0.0704|    0.47 GB|   297,819|28.29|0.8553|-    |-     |
|cfsr  2x bf16                      |   14.23|  0.0703|    0.45 GB|   291,324|32.28|0.9300|-    |-     |
|cfsr  1x bf16                      |   14.28|  0.0700|    0.43 GB|   287,427|-    |-     |-    |-     |

### compact
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|compact  4x fp16                   |  212.90|  0.0047|    0.21 GB|   621,424|-    |-     |-    |-     |
|compact  3x fp16                   |  224.23|  0.0045|    0.13 GB|   609,307|-    |-     |-    |-     |
|compact  2x fp16                   |  232.26|  0.0043|    0.10 GB|   600,652|-    |-     |-    |-     |
|compact  1x fp16                   |  233.17|  0.0043|    0.09 GB|   595,459|-    |-     |-    |-     |

### dat
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|dat  4x bf16                       |    0.28|  3.6361|    4.00 GB|14,802,051|27.87|0.8343|-    |-     |
|dat  3x bf16                       |    0.29|  3.4738|    3.95 GB|14,838,979|30.18|0.8886|-    |-     |
|dat  2x bf16                       |    0.28|  3.5183|    3.91 GB|14,654,339|34.37|0.9458|-    |-     |
|dat  1x bf16                       |    0.28|  3.5470|    3.89 GB|14,506,627|-    |-     |-    |-     |

### dat_2
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|dat_2  4x bf16                     |    0.28|  3.5591|    3.97 GB|11,212,131|27.86|0.8341|-    |-     |
|dat_2  3x bf16                     |    0.28|  3.5216|    3.93 GB|11,249,059|30.13|0.8878|-    |-     |
|dat_2  2x bf16                     |    0.28|  3.5155|    3.89 GB|11,064,419|34.31|0.9457|-    |-     |
|dat_2  1x bf16                     |    0.28|  3.5109|    3.87 GB|10,916,707|-    |-     |-    |-     |

### dat_light
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|dat_light  4x bf16                 |    0.64|  1.5737|    2.77 GB|   572,766|26.64|0.8033|-    |-     |
|dat_light  3x bf16                 |    0.64|  1.5557|    2.72 GB|   561,405|28.89|0.8666|-    |-     |
|dat_light  2x bf16                 |    0.63|  1.5928|    2.68 GB|   553,290|32.89|0.9346|-    |-     |
|dat_light  1x bf16                 |    0.63|  1.5792|    2.66 GB|   548,421|-    |-     |-    |-     |

### dat_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|dat_s  4x bf16                     |    0.52|  1.9124|    2.90 GB|11,212,131|27.68|0.8300|-    |-     |
|dat_s  3x bf16                     |    0.58|  1.7248|    2.85 GB|11,249,059|29.98|0.8846|-    |-     |
|dat_s  2x bf16                     |    0.58|  1.7347|    2.82 GB|11,064,419|34.12|0.9444|-    |-     |
|dat_s  1x bf16                     |    0.58|  1.7285|    2.80 GB|10,916,707|-    |-     |-    |-     |

### drct
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|drct  4x bf16                      |    0.19|  5.3507|    6.33 GB|14,139,579|28.06|0.8378|-    |-     |
|drct  3x bf16                      |    0.19|  5.3548|    6.29 GB|14,176,507|30.34|0.8910|-    |-     |
|drct  2x bf16                      |    0.19|  5.2967|    6.25 GB|13,991,867|34.54|0.9474|-    |-     |
|drct  1x bf16                      |    0.19|  5.3284|    6.23 GB|13,844,155|-    |-     |-    |-     |

### drct_l
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|drct_l  4x bf16                    |    0.09| 10.6944|    6.47 GB|27,580,719|28.70|0.8508|-    |-     |
|drct_l  3x bf16                    |    0.09| 10.6907|    6.42 GB|27,617,647|31.14|0.9004|-    |-     |
|drct_l  2x bf16                    |    0.09| 10.5809|    6.39 GB|27,433,007|35.17|0.9516|-    |-     |
|drct_l  1x bf16                    |    0.09| 10.6220|    6.36 GB|27,285,295|-    |-     |-    |-     |

### drct_xl
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|drct_xl  4x bf16                   |    0.08| 12.4896|    6.51 GB|32,061,099|-    |-     |-    |-     |
|drct_xl  3x bf16                   |    0.08| 12.3947|    6.47 GB|32,098,027|-    |-     |-    |-     |
|drct_xl  2x bf16                   |    0.08| 12.4350|    6.43 GB|31,913,387|-    |-     |-    |-     |
|drct_xl  1x bf16                   |    0.08| 12.3722|    6.41 GB|31,765,675|-    |-     |-    |-     |

### eimn_a
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|eimn_a  4x fp16                    |    6.08|  0.1646|    0.91 GB|   880,870|26.68|0.8027|-    |-     |
|eimn_a  3x fp16                    |    6.07|  0.1646|    0.89 GB|   868,753|28.87|0.8660|-    |-     |
|eimn_a  2x fp16                    |    6.11|  0.1636|    0.87 GB|   860,098|33.15|0.9373|-    |-     |
|eimn_a  1x fp16                    |    6.09|  0.1642|    0.86 GB|   854,905|-    |-     |-    |-     |

### eimn_l
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|eimn_l  4x fp16                    |    5.32|  0.1881|    0.94 GB| 1,002,496|26.88|0.8084|-    |-     |
|eimn_l  3x fp16                    |    5.33|  0.1876|    0.91 GB|   990,379|29.05|0.8698|-    |-     |
|eimn_l  2x fp16                    |    4.55|  0.2198|    0.88 GB|   981,724|33.23|0.9381|-    |-     |
|eimn_l  1x fp16                    |    5.32|  0.1879|    0.86 GB|   976,531|-    |-     |-    |-     |

### esrgan use_pixel_unshuffle=False
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|esrgan use_pixel_unshuffle=False 4x fp16|    4.51|  0.2218|    2.50 GB|16,697,987|27.03|0.8153|26.73|0.8072|
|esrgan use_pixel_unshuffle=False 3x fp16|    4.82|  0.2077|    1.46 GB|16,661,059|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=False 2x fp16|    4.97|  0.2013|    0.70 GB|16,661,059|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=False 1x fp16|    5.02|  0.1990|    0.44 GB|16,624,131|-    |-     |-    |-     |

### esrgan use_pixel_unshuffle=True
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|esrgan use_pixel_unshuffle=True 4x fp16|    4.51|  0.2216|    2.50 GB|16,697,987|27.03|0.8153|26.73|0.8072|
|esrgan use_pixel_unshuffle=True 3x fp16|    4.85|  0.2063|    1.46 GB|16,661,059|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=True 2x fp16|   22.81|  0.0438|    0.71 GB|16,703,171|-    |-     |-    |-     |
|esrgan use_pixel_unshuffle=True 1x fp16|   60.81|  0.0164|    0.26 GB|16,723,907|-    |-     |-    |-     |

### esrgan_lite
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|esrgan_lite  4x fp16               |   11.94|  0.0838|    1.27 GB| 5,021,155|-    |-     |-    |-     |
|esrgan_lite  3x fp16               |   12.88|  0.0777|    0.73 GB| 5,011,907|-    |-     |-    |-     |
|esrgan_lite  2x fp16               |   57.17|  0.0175|    0.35 GB| 5,023,747|-    |-     |-    |-     |
|esrgan_lite  1x fp16               |   94.89|  0.0105|    0.12 GB| 5,034,115|-    |-     |-    |-     |

### flexnet
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|flexnet  4x fp16                   |    3.36|  0.2976|    1.33 GB| 3,045,136|-    |-     |-    |-     |
|flexnet  3x fp16                   |    3.36|  0.2973|    1.31 GB| 3,020,923|-    |-     |-    |-     |
|flexnet  2x fp16                   |    3.39|  0.2947|    1.29 GB| 3,003,628|-    |-     |-    |-     |
|flexnet  1x fp16                   |    3.37|  0.2969|    1.28 GB| 2,993,251|-    |-     |-    |-     |

### hat_l
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hat_l  4x bf16                     |    0.31|  3.2575|   10.47 GB|40,846,575|28.60|0.8498|-    |-     |
|hat_l  3x bf16                     |    0.31|  3.2370|   10.42 GB|40,883,503|30.92|0.8981|-    |-     |
|hat_l  2x bf16                     |    0.31|  3.2445|   10.38 GB|40,698,863|35.09|0.9513|-    |-     |
|hat_l  1x bf16                     |    0.31|  3.2257|   10.36 GB|40,551,151|-    |-     |-    |-     |

### hat_m
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hat_m  4x bf16                     |    0.58|  1.7290|   10.35 GB|20,772,507|27.97|0.8368|-    |-     |
|hat_m  3x bf16                     |    0.59|  1.7048|   10.30 GB|20,809,435|30.23|0.8896|-    |-     |
|hat_m  2x bf16                     |    0.58|  1.7117|   10.27 GB|20,624,795|34.45|0.9466|-    |-     |
|hat_m  1x bf16                     |    0.59|  1.6950|   10.25 GB|20,477,083|-    |-     |-    |-     |

### hat_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hat_s  4x bf16                     |    0.66|  1.5129|    9.91 GB| 9,621,183|27.87|0.8346|-    |-     |
|hat_s  3x bf16                     |    0.67|  1.4947|    9.86 GB| 9,658,111|30.15|0.8879|-    |-     |
|hat_s  2x bf16                     |    0.67|  1.4978|    9.83 GB| 9,473,471|34.31|0.9459|-    |-     |
|hat_s  1x bf16                     |    0.67|  1.4847|    9.80 GB| 9,325,759|-    |-     |-    |-     |

### hit_sir
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hit_sir  4x bf16                   |    5.07|  0.1971|    1.37 GB|   791,540|-    |-     |26.71|0.8045|
|hit_sir  3x bf16                   |    5.10|  0.1960|    1.34 GB|   780,179|-    |-     |28.93|0.8673|
|hit_sir  2x bf16                   |    5.13|  0.1948|    1.31 GB|   772,064|-    |-     |33.02|0.9365|
|hit_sir  1x bf16                   |    5.10|  0.1962|    1.29 GB|   767,195|-    |-     |-    |-     |

### hit_sng
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hit_sng  4x bf16                   |    3.89|  0.2571|    1.40 GB| 1,032,060|-    |-     |26.75|0.8053|
|hit_sng  3x bf16                   |    3.91|  0.2556|    1.35 GB| 1,020,699|-    |-     |28.91|0.8671|
|hit_sng  2x bf16                   |    3.94|  0.2540|    1.32 GB| 1,012,584|-    |-     |33.01|0.9360|
|hit_sng  1x bf16                   |    3.86|  0.2587|    1.30 GB| 1,007,715|-    |-     |-    |-     |

### hit_srf
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|hit_srf  4x bf16                   |    4.15|  0.2407|    1.40 GB|   866,420|-    |-     |26.80|0.8069|
|hit_srf  3x bf16                   |    4.17|  0.2396|    1.35 GB|   855,059|-    |-     |28.99|0.8687|
|hit_srf  2x bf16                   |    4.20|  0.2382|    1.32 GB|   846,944|-    |-     |33.13|0.9372|
|hit_srf  1x bf16                   |    4.13|  0.2419|    1.29 GB|   842,075|-    |-     |-    |-     |

### lmlt_base
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|lmlt_base  4x fp16                 |   14.99|  0.0667|    0.69 GB|   671,808|26.44|0.7949|-    |-     |
|lmlt_base  3x fp16                 |   15.01|  0.0666|    0.65 GB|   660,447|28.48|0.8581|-    |-     |
|lmlt_base  2x fp16                 |   15.14|  0.0661|    0.63 GB|   652,332|32.52|0.9316|-    |-     |
|lmlt_base  1x fp16                 |   15.05|  0.0665|    0.61 GB|   647,463|-    |-     |-    |-     |

### lmlt_large
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|lmlt_large  4x fp16                |   10.26|  0.0975|    0.90 GB| 1,295,328|26.63|0.8001|-    |-     |
|lmlt_large  3x fp16                |   10.28|  0.0973|    0.88 GB| 1,279,431|28.72|0.8628|-    |-     |
|lmlt_large  2x fp16                |   10.36|  0.0965|    0.86 GB| 1,268,076|32.75|0.9336|-    |-     |
|lmlt_large  1x fp16                |   10.25|  0.0976|    0.85 GB| 1,261,263|-    |-     |-    |-     |

### lmlt_tiny
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|lmlt_tiny  4x fp16                 |   28.29|  0.0353|    0.40 GB|   251,040|26.08|0.7838|-    |-     |
|lmlt_tiny  3x fp16                 |   28.42|  0.0352|    0.38 GB|   244,215|28.10|0.8503|-    |-     |
|lmlt_tiny  2x fp16                 |   28.71|  0.0348|    0.36 GB|   239,340|32.04|0.9273|-    |-     |
|lmlt_tiny  1x fp16                 |   28.79|  0.0347|    0.35 GB|   236,415|-    |-     |-    |-     |

### man
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|man  4x fp16                       |    0.86|  1.1607|    1.56 GB| 8,712,612|27.26|0.8197|-    |-     |
|man  3x fp16                       |    0.86|  1.1608|    1.54 GB| 8,678,571|29.52|0.8782|-    |-     |
|man  2x fp16                       |    0.85|  1.1804|    1.52 GB| 8,654,256|33.73|0.9422|-    |-     |
|man  1x fp16                       |    0.86|  1.1600|    1.51 GB| 8,639,667|-    |-     |-    |-     |

### man_light
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|man_light  4x fp16                 |    4.39|  0.2278|    0.56 GB|   842,892|26.70|0.8052|-    |-     |
|man_light  3x fp16                 |    4.39|  0.2276|    0.53 GB|   831,531|-    |-     |-    |-     |
|man_light  2x fp16                 |    4.40|  0.2275|    0.51 GB|   823,416|-    |-     |-    |-     |
|man_light  1x fp16                 |    4.41|  0.2270|    0.50 GB|   818,547|-    |-     |-    |-     |

### man_tiny
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|man_tiny  4x fp16                  |   27.07|  0.0369|    0.45 GB|   150,024|25.84|0.7786|-    |-     |
|man_tiny  3x fp16                  |   27.47|  0.0364|    0.43 GB|   140,931|-    |-     |-    |-     |
|man_tiny  2x fp16                  |   27.44|  0.0364|    0.41 GB|   134,436|-    |-     |-    |-     |
|man_tiny  1x fp16                  |   27.42|  0.0365|    0.40 GB|   130,539|-    |-     |-    |-     |

### metaflexnet
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|metaflexnet  4x fp16               |    9.60|  0.1042|    1.31 GB|38,053,568|-    |-     |-    |-     |
|metaflexnet  3x fp16               |    9.61|  0.1040|    1.29 GB|38,035,403|-    |-     |-    |-     |
|metaflexnet  2x fp16               |    9.67|  0.1034|    1.27 GB|38,022,428|-    |-     |-    |-     |
|metaflexnet  1x fp16               |    9.54|  0.1048|    1.26 GB|38,014,643|-    |-     |-    |-     |

### mosr
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|mosr  4x fp16                      |   11.38|  0.0879|    0.51 GB| 4,287,600|-    |-     |-    |-     |
|mosr  3x fp16                      |   11.40|  0.0877|    0.49 GB| 4,275,483|-    |-     |-    |-     |
|mosr  2x fp16                      |   11.41|  0.0876|    0.47 GB| 4,266,828|-    |-     |-    |-     |
|mosr  1x fp16                      |   11.38|  0.0879|    0.46 GB| 4,261,635|-    |-     |-    |-     |

### mosr_t
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|mosr_t  4x fp16                    |   63.67|  0.0157|    0.39 GB|   609,888|-    |-     |-    |-     |
|mosr_t  3x fp16                    |   64.63|  0.0155|    0.36 GB|   600,795|-    |-     |-    |-     |
|mosr_t  2x fp16                    |   65.09|  0.0154|    0.34 GB|   594,300|-    |-     |-    |-     |
|mosr_t  1x fp16                    |   64.53|  0.0155|    0.33 GB|   590,403|-    |-     |-    |-     |

### omnisr
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|omnisr  4x fp16                    |    7.60|  0.1316|    1.24 GB|   805,376|26.95|0.8105|26.64|0.8018|
|omnisr  3x fp16                    |    7.60|  0.1316|    1.20 GB|   793,259|29.12|0.8712|28.84|0.8656|
|omnisr  2x fp16                    |    7.61|  0.1315|    1.18 GB|   784,604|33.30|0.9386|33.05|0.9363|
|omnisr  1x fp16                    |    7.62|  0.1312|    1.16 GB|   779,411|-    |-     |-    |-     |

### plksr
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|plksr  4x fp16                     |   15.77|  0.0634|    0.32 GB| 7,386,096|26.85|0.8097|26.69|0.8054|
|plksr  3x fp16                     |   15.74|  0.0635|    0.28 GB| 7,373,979|29.10|0.8713|28.86|0.8666|
|plksr  2x fp16                     |   15.83|  0.0632|    0.26 GB| 7,365,324|33.36|0.9395|32.99|0.9365|
|plksr  1x fp16                     |   15.84|  0.0631|    0.24 GB| 7,360,131|-    |-     |-    |-     |

### plksr_tiny
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|plksr_tiny  4x fp16                |   49.36|  0.0203|    0.32 GB| 2,370,544|26.34|0.7942|26.12|0.7888|
|plksr_tiny  3x fp16                |   50.29|  0.0199|    0.27 GB| 2,358,427|28.51|0.8599|28.35|0.8571|
|plksr_tiny  2x fp16                |   50.54|  0.0198|    0.24 GB| 2,349,772|32.58|0.9328|32.43|0.9314|
|plksr_tiny  1x fp16                |   50.52|  0.0198|    0.22 GB| 2,344,579|-    |-     |-    |-     |

### rcan
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|rcan  4x fp16                      |    7.04|  0.1420|    1.43 GB|15,592,379|-    |-     |26.82|0.8087|
|rcan  3x fp16                      |    7.55|  0.1324|    0.88 GB|15,629,307|-    |-     |29.09|0.8702|
|rcan  2x fp16                      |    7.77|  0.1288|    0.49 GB|15,444,667|-    |-     |33.34|0.9384|
|rcan  1x fp16                      |    7.91|  0.1265|    0.29 GB|15,296,955|-    |-     |-    |-     |

### realcugan
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|realcugan  4x fp16                 |   60.97|  0.0164|    1.01 GB| 1,406,812|-    |-     |-    |-     |
|realcugan  3x fp16                 |   34.27|  0.0292|    1.74 GB| 1,286,326|-    |-     |-    |-     |
|realcugan  2x fp16                 |   81.23|  0.0123|    0.79 GB| 1,284,598|-    |-     |-    |-     |
|realcugan  1x fp16                 |-       |-       |-       |-         |-|-|-||

### realplksr dysample layer_norm=False
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|realplksr dysample layer_norm=False 4x fp16|    5.72|  0.1747|    2.24 GB| 7,402,243|-    |-     |-    |-     |
|realplksr dysample layer_norm=False 3x fp16|    5.95|  0.1681|    0.81 GB| 7,380,617|-    |-     |-    |-     |
|realplksr dysample layer_norm=False 2x fp16|    6.06|  0.1651|    0.40 GB| 7,369,747|-    |-     |-    |-     |
|realplksr dysample layer_norm=False 1x fp16|    6.10|  0.1639|    0.39 GB| 7,363,757|-    |-     |-    |-     |

### realplksr dysample layer_norm=True
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|realplksr dysample layer_norm=True 4x fp16|    9.05|  0.1105|    2.27 GB| 7,402,243|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 3x fp16|    9.71|  0.1030|    0.83 GB| 7,380,617|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 2x fp16|    9.94|  0.1006|    0.33 GB| 7,369,747|-    |-     |-    |-     |
|realplksr dysample layer_norm=True 1x fp16|   10.01|  0.0999|    0.32 GB| 7,363,757|-    |-     |-    |-     |

### realplksr pixelshuffle layer_norm=False
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle layer_norm=False 4x fp16|    6.08|  0.1644|    0.47 GB| 7,389,680|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=False 3x fp16|    6.10|  0.1639|    0.43 GB| 7,377,563|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=False 2x fp16|    6.09|  0.1642|    0.41 GB| 7,368,908|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=False 1x fp16|    6.11|  0.1636|    0.39 GB| 7,363,715|-    |-     |-    |-     |

### realplksr pixelshuffle layer_norm=True
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|realplksr pixelshuffle layer_norm=True 4x fp16|    9.95|  0.1005|    0.40 GB| 7,389,680|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=True 3x fp16|   10.05|  0.0995|    0.36 GB| 7,377,563|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=True 2x fp16|   10.08|  0.0992|    0.34 GB| 7,368,908|-    |-     |-    |-     |
|realplksr pixelshuffle layer_norm=True 1x fp16|   10.09|  0.0991|    0.32 GB| 7,363,715|-    |-     |-    |-     |

### rgt
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|rgt  4x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt  3x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt  2x bf16                       |-       |-       |-       |-         |-|-|-||
|rgt  1x bf16                       |-       |-       |-       |-         |-|-|-||

### rgt_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|rgt_s  4x bf16                     |-       |-       |-       |-         |-|-|-||
|rgt_s  3x bf16                     |-       |-       |-       |-         |-|-|-||
|rgt_s  2x bf16                     |-       |-       |-       |-         |-|-|-||
|rgt_s  1x bf16                     |-       |-       |-       |-         |-|-|-||

### scunet_aaf6aa
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|scunet_aaf6aa  4x fp16             |   10.98|  0.0911|    3.43 GB|15,207,468|-    |-     |-    |-     |
|scunet_aaf6aa  3x fp16             |-       |-       |-       |-         |-|-|-||
|scunet_aaf6aa  2x fp16             |   14.18|  0.0705|    1.04 GB|15,170,540|-    |-     |-    |-     |
|scunet_aaf6aa  1x fp16             |   28.40|  0.0352|    0.80 GB| 9,699,756|-    |-     |-    |-     |

### span
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|span  4x fp16                      |  107.95|  0.0093|    0.63 GB| 2,236,728|26.18|0.7879|-    |-     |
|span  3x fp16                      |  109.90|  0.0091|    0.61 GB| 2,227,635|-    |-     |-    |-     |
|span  2x fp16                      |  113.05|  0.0088|    0.59 GB| 2,221,140|32.24|0.9294|-    |-     |
|span  1x fp16                      |  103.50|  0.0097|    0.58 GB| 2,217,243|-    |-     |-    |-     |

### spanplus
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|spanplus  4x fp16                  |   51.60|  0.0194|    2.19 GB| 2,228,507|-    |-     |-    |-     |
|spanplus  3x fp16                  |   68.09|  0.0147|    1.24 GB| 2,223,075|-    |-     |-    |-     |
|spanplus  2x fp16                  |   89.46|  0.0112|    0.58 GB| 2,219,195|-    |-     |-    |-     |
|spanplus  1x fp16                  |   94.02|  0.0106|    0.30 GB| 2,216,867|-    |-     |-    |-     |

### spanplus_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|spanplus_s  4x fp16                |   66.83|  0.0150|    1.58 GB|   687,707|-    |-     |-    |-     |
|spanplus_s  3x fp16                |   95.46|  0.0105|    0.90 GB|   684,067|-    |-     |-    |-     |
|spanplus_s  2x fp16                |  131.36|  0.0076|    0.42 GB|   681,467|-    |-     |-    |-     |
|spanplus_s  1x fp16                |  100.99|  0.0099|    0.20 GB|   679,907|-    |-     |-    |-     |

### spanplus_st
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|spanplus_st  4x fp16               |  112.88|  0.0089|    0.35 GB| 2,236,728|-    |-     |-    |-     |
|spanplus_st  3x fp16               |  114.76|  0.0087|    0.33 GB| 2,227,635|-    |-     |-    |-     |
|spanplus_st  2x fp16               |  117.93|  0.0085|    0.31 GB| 2,221,140|-    |-     |-    |-     |
|spanplus_st  1x fp16               |  106.70|  0.0094|    0.30 GB| 2,217,243|-    |-     |-    |-     |

### spanplus_sts
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|spanplus_sts  4x fp16              |  175.02|  0.0057|    0.25 GB|   693,160|-    |-     |-    |-     |
|spanplus_sts  3x fp16              |  178.94|  0.0056|    0.23 GB|   687,091|-    |-     |-    |-     |
|spanplus_sts  2x fp16              |  181.31|  0.0055|    0.21 GB|   682,756|-    |-     |-    |-     |
|spanplus_sts  1x fp16              |  163.29|  0.0061|    0.20 GB|   680,155|-    |-     |-    |-     |

### srformer
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|srformer  4x bf16                  |    0.29|  3.4739|    3.68 GB|10,543,503|27.68|0.8311|-    |-     |
|srformer  3x bf16                  |    0.29|  3.4454|    3.64 GB|10,580,431|30.04|0.8865|-    |-     |
|srformer  2x bf16                  |    0.29|  3.4356|    3.61 GB|10,395,791|34.09|0.9449|-    |-     |
|srformer  1x bf16                  |    0.29|  3.4595|    3.60 GB|10,248,079|-    |-     |-    |-     |

### srformer_light
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|srformer_light  4x bf16            |    1.01|  0.9882|    1.52 GB|   872,748|26.67|0.8032|-    |-     |
|srformer_light  3x bf16            |    1.06|  0.9402|    1.48 GB|   861,387|28.81|0.8655|-    |-     |
|srformer_light  2x bf16            |    1.06|  0.9410|    1.44 GB|   853,272|32.91|0.9353|-    |-     |
|srformer_light  1x bf16            |    1.07|  0.9342|    1.42 GB|   848,403|-    |-     |-    |-     |

### superultracompact
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|superultracompact  4x fp16         |  838.87|  0.0012|    0.21 GB|    52,968|-    |-     |-    |-     |
|superultracompact  3x fp16         | 1076.28|  0.0009|    0.12 GB|    48,411|-    |-     |-    |-     |
|superultracompact  2x fp16         | 1295.61|  0.0008|    0.06 GB|    45,156|-    |-     |-    |-     |
|superultracompact  1x fp16         | 1311.01|  0.0008|    0.04 GB|    43,203|-    |-     |-    |-     |

### swin2sr_l
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swin2sr_l  4x bf16                 |    0.41|  2.4517|    3.43 GB|28,785,859|-    |-     |-    |-     |
|swin2sr_l  3x bf16                 |-       |-       |-       |-         |-|-|-||
|swin2sr_l  2x bf16                 |-       |-       |-       |-         |-|-|-||
|swin2sr_l  1x bf16                 |-       |-       |-       |-         |-|-|-||

### swin2sr_m
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swin2sr_m  4x bf16                 |    0.62|  1.6228|    2.56 GB|12,239,283|27.51|0.8271|-    |-     |
|swin2sr_m  3x bf16                 |    0.63|  1.5762|    2.52 GB|12,276,211|-    |-     |-    |-     |
|swin2sr_m  2x bf16                 |    0.63|  1.5913|    2.48 GB|12,091,571|33.89|0.9431|-    |-     |
|swin2sr_m  1x bf16                 |    0.64|  1.5707|    2.46 GB|11,943,859|-    |-     |-    |-     |

### swin2sr_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swin2sr_s  4x bf16                 |    0.95|  1.0517|    1.51 GB| 1,024,824|-    |-     |-    |-     |
|swin2sr_s  3x bf16                 |    1.02|  0.9775|    1.46 GB| 1,013,463|-    |-     |-    |-     |
|swin2sr_s  2x bf16                 |    1.04|  0.9614|    1.42 GB| 1,005,348|32.85|0.9349|-    |-     |
|swin2sr_s  1x bf16                 |    1.03|  0.9698|    1.40 GB| 1,000,479|-    |-     |-    |-     |

### swinir_l
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swinir_l  4x bf16                  |    0.47|  2.1205|    3.61 GB|28,013,059|-    |-     |-    |-     |
|swinir_l  3x bf16                  |-       |-       |-       |-         |-|-|-||
|swinir_l  2x bf16                  |    0.48|  2.0876|    3.53 GB|27,976,131|-    |-     |-    |-     |
|swinir_l  1x bf16                  |    0.48|  2.1042|    3.52 GB|27,976,131|-    |-     |-    |-     |

### swinir_m
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swinir_m  4x bf16                  |    0.71|  1.4041|    2.70 GB|11,900,199|27.45|0.8254|-    |-     |
|swinir_m  3x bf16                  |    0.72|  1.3885|    2.63 GB|11,937,127|29.75|0.8826|-    |-     |
|swinir_m  2x bf16                  |    0.72|  1.3886|    2.62 GB|11,752,487|33.81|0.9427|-    |-     |
|swinir_m  1x bf16                  |    0.71|  1.4055|    2.60 GB|11,604,775|-    |-     |-    |-     |

### swinir_s
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|swinir_s  4x bf16                  |    1.08|  0.9258|    1.61 GB|   929,628|26.47|0.7980|-    |-     |
|swinir_s  3x bf16                  |    1.08|  0.9261|    1.56 GB|   918,267|28.66|0.8624|-    |-     |
|swinir_s  2x bf16                  |    1.09|  0.9213|    1.53 GB|   910,152|32.76|0.9340|-    |-     |
|swinir_s  1x bf16                  |    1.07|  0.9328|    1.50 GB|   905,283|-    |-     |-    |-     |

### tscunet
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|tscunet  4x fp16                   |-       |-       |-       |-         |-|-|-||
|tscunet  3x fp16                   |-       |-       |-       |-         |-|-|-||
|tscunet  2x fp16                   |-       |-       |-       |-         |-|-|-||
|tscunet  1x fp16                   |-       |-       |-       |-         |-|-|-||

### ultracompact
(1, 3, 480, 640) input, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|PSNR (DF2K)|SSIM (DF2K)|PSNR (DIV2K)|SSIM (DIV2K)
|:-|-:|-:|-:|-:|-:|-:|-:|-:|
|ultracompact  4x fp16              |  360.66|  0.0028|    0.21 GB|   325,488|-    |-     |-    |-     |
|ultracompact  3x fp16              |  395.01|  0.0025|    0.13 GB|   313,371|-    |-     |-    |-     |
|ultracompact  2x fp16              |  430.14|  0.0023|    0.10 GB|   304,716|-    |-     |-    |-     |
|ultracompact  1x fp16              |  437.78|  0.0023|    0.09 GB|   299,523|-    |-     |-    |-     |