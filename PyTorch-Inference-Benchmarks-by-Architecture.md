All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

## By Scale

### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  4x     |  560.54|  0.0018|    0.23 GB|    52,968|
|ultracompact  4x          |  141.72|  0.0071|    0.27 GB|   325,488|
|spanplus_sts  4x          |  139.90|  0.0071|    0.49 GB|   693,160|
|compact  4x               |   78.73|  0.0127|    0.27 GB|   621,424|
|spanplus_s  4x            |   68.39|  0.0146|    1.09 GB|   687,707|
|span  4x                  |   58.73|  0.0170|    1.23 GB| 2,236,728|
|spanplus_st  4x           |   58.62|  0.0171|    0.68 GB| 2,236,728|
|spanplus  4x              |   40.62|  0.0246|    1.43 GB| 2,228,507|
|mosr_t  4x                |   38.30|  0.0261|    0.70 GB|   609,888|
|realcugan  4x             |   26.87|  0.0372|    1.93 GB| 1,406,812|
|lmlt_tiny  4x             |   20.24|  0.0494|    0.54 GB|   251,040|
|artcnn  4x                |   12.49|  0.0801|    0.69 GB| 3,864,048|
|lmlt_base  4x             |   11.79|  0.0848|    0.72 GB|   671,808|
|lmlt_large  4x            |    8.37|  0.1194|    0.95 GB| 1,295,328|
|mosr  4x                  |    6.60|  0.1515|    0.91 GB| 4,287,600|
|esrgan_lite  4x           |    5.94|  0.1684|    1.31 GB| 5,021,155|
|scunet_aaf6aa  4x         |    5.65|  0.1770|    3.58 GB|15,207,468|
|omnisr  4x                |    4.88|  0.2048|    1.45 GB|   805,376|
|hit_sir  4x               |    3.14|  0.3185|    2.08 GB|   791,540|
|hit_sng  4x               |    2.63|  0.3808|    2.08 GB| 1,032,060|
|plksr  4x                 |    2.57|  0.3888|    0.52 GB| 7,386,096|
|hit_srf  4x               |    2.56|  0.3910|    2.08 GB|   866,420|
|realplksr pixelshuffle 4x |    2.23|  0.4490|    0.52 GB| 7,389,680|
|realplksr dysample 4x     |    2.17|  0.4609|    1.43 GB| 7,402,243|
|esrgan  4x                |    1.81|  0.5530|    2.53 GB|16,697,987|
|atd_light  4x             |    1.09|  0.9175|    3.72 GB|   768,792|
|srformer_light  4x        |    1.08|  0.9259|    1.61 GB|   872,748|
|swinir_s  4x              |    1.07|  0.9325|    1.78 GB|   929,628|
|swinir_m  4x              |    0.70|  1.4261|    3.19 GB|11,900,199|
|hat_s  4x                 |    0.50|  2.0032|   10.92 GB| 9,621,183|
|hat_m  4x                 |    0.44|  2.2666|   11.60 GB|20,772,507|
|swinir_l  4x              |    0.42|  2.3909|    4.25 GB|28,013,059|
|dat_2  4x                 |    0.28|  3.5412|    4.98 GB|11,212,131|
|srformer  4x              |    0.28|  3.5527|    3.95 GB|10,543,503|
|atd  4x                   |    0.28|  3.6309|    7.94 GB|20,260,929|
|rgt_s  4x                 |    0.25|  4.0295|   17.66 GB|10,198,767|
|hat_l  4x                 |    0.23|  4.3483|   11.68 GB|40,846,575|
|rgt  4x                   |    0.20|  4.9803|   17.70 GB|13,365,543|
|drct  4x                  |    0.19|  5.2961|    7.09 GB|14,139,579|
|drct_l  4x                |    0.09| 10.5712|    7.21 GB|27,580,719|
|drct_xl  4x               |    0.08| 12.3598|    7.25 GB|32,061,099|
|tscunet  4x               |-       |-       |-       |-         |

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  3x     |  737.47|  0.0014|    0.14 GB|    48,411|
|ultracompact  3x          |  152.99|  0.0065|    0.22 GB|   313,371|
|spanplus_sts  3x          |  141.55|  0.0071|    0.44 GB|   687,091|
|spanplus_s  3x            |   86.29|  0.0116|    0.64 GB|   684,067|
|compact  3x               |   81.85|  0.0122|    0.22 GB|   609,307|
|spanplus_st  3x           |   62.35|  0.0160|    0.63 GB| 2,227,635|
|span  3x                  |   59.07|  0.0169|    1.19 GB| 2,227,635|
|spanplus  3x              |   48.03|  0.0208|    0.81 GB| 2,223,075|
|mosr_t  3x                |   38.68|  0.0259|    0.65 GB|   600,795|
|lmlt_tiny  3x             |   20.47|  0.0489|    0.49 GB|   244,215|
|realcugan  3x             |   16.40|  0.0610|    3.43 GB| 1,286,326|
|artcnn  3x                |   12.53|  0.0798|    0.64 GB| 3,845,883|
|lmlt_base  3x             |   11.81|  0.0847|    0.67 GB|   660,447|
|lmlt_large  3x            |    8.40|  0.1190|    0.90 GB| 1,279,431|
|mosr  3x                  |    6.62|  0.1510|    0.86 GB| 4,275,483|
|esrgan_lite  3x           |    6.25|  0.1599|    0.79 GB| 5,011,907|
|omnisr  3x                |    4.89|  0.2046|    1.40 GB|   793,259|
|hit_sir  3x               |    3.14|  0.3181|    2.03 GB|   780,179|
|hit_sng  3x               |    2.63|  0.3803|    2.03 GB| 1,020,699|
|plksr  3x                 |    2.59|  0.3868|    0.47 GB| 7,373,979|
|hit_srf  3x               |    2.56|  0.3899|    2.03 GB|   855,059|
|realplksr pixelshuffle 3x |    2.24|  0.4470|    0.47 GB| 7,377,563|
|realplksr dysample 3x     |    2.21|  0.4526|    0.56 GB| 7,380,617|
|esrgan  3x                |    1.84|  0.5445|    1.46 GB|16,661,059|
|atd_light  3x             |    1.09|  0.9153|    3.67 GB|   759,699|
|swinir_s  3x              |    1.09|  0.9170|    1.73 GB|   918,267|
|srformer_light  3x        |    1.08|  0.9301|    1.56 GB|   861,387|
|swinir_m  3x              |    0.71|  1.4176|    3.12 GB|11,937,127|
|hat_s  3x                 |    0.51|  1.9758|   10.87 GB| 9,658,111|
|hat_m  3x                 |    0.45|  2.2460|   11.55 GB|20,809,435|
|srformer  3x              |    0.29|  3.4659|    3.90 GB|10,580,431|
|dat_2  3x                 |    0.28|  3.5438|    4.93 GB|11,249,059|
|atd  3x                   |    0.28|  3.6223|    7.98 GB|20,297,857|
|rgt_s  3x                 |    0.25|  3.9464|   17.61 GB|10,235,695|
|hat_l  3x                 |    0.23|  4.3344|   11.63 GB|40,883,503|
|rgt  3x                   |    0.21|  4.8299|   17.65 GB|13,402,471|
|drct  3x                  |    0.19|  5.3189|    7.05 GB|14,176,507|
|drct_l  3x                |    0.09| 10.6748|    7.16 GB|27,617,647|
|drct_xl  3x               |    0.08| 12.3384|    7.20 GB|32,098,027|
|swinir_l  3x              |-       |-       |-       |-         |
|scunet_aaf6aa  3x         |-       |-       |-       |-         |
|tscunet  3x               |-       |-       |-       |-         |

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  2x     |  788.64|  0.0013|    0.09 GB|    45,156|
|ultracompact  2x          |  156.10|  0.0064|    0.19 GB|   304,716|
|spanplus_sts  2x          |  146.80|  0.0068|    0.41 GB|   682,756|
|spanplus_s  2x            |  112.91|  0.0089|    0.41 GB|   681,467|
|compact  2x               |   82.92|  0.0121|    0.19 GB|   600,652|
|spanplus_st  2x           |   62.76|  0.0159|    0.60 GB| 2,221,140|
|span  2x                  |   61.21|  0.0163|    1.15 GB| 2,221,140|
|spanplus  2x              |   56.07|  0.0178|    0.60 GB| 2,219,195|
|mosr_t  2x                |   38.76|  0.0258|    0.62 GB|   594,300|
|realcugan  2x             |   34.62|  0.0289|    1.54 GB| 1,284,598|
|esrgan_lite  2x           |   28.69|  0.0349|    0.35 GB| 5,023,747|
|lmlt_tiny  2x             |   20.34|  0.0492|    0.46 GB|   239,340|
|artcnn  2x                |   12.56|  0.0796|    0.60 GB| 3,832,908|
|lmlt_base  2x             |   11.84|  0.0844|    0.63 GB|   652,332|
|esrgan  2x                |    8.61|  0.1162|    0.69 GB|16,703,171|
|lmlt_large  2x            |    8.39|  0.1192|    0.87 GB| 1,268,076|
|scunet_aaf6aa  2x         |    7.03|  0.1422|    1.46 GB|15,170,540|
|mosr  2x                  |    6.63|  0.1508|    0.83 GB| 4,266,828|
|omnisr  2x                |    4.89|  0.2044|    1.37 GB|   784,604|
|hit_sir  2x               |    3.15|  0.3177|    2.00 GB|   772,064|
|hit_sng  2x               |    2.63|  0.3804|    2.00 GB| 1,012,584|
|plksr  2x                 |    2.58|  0.3877|    0.43 GB| 7,365,324|
|hit_srf  2x               |    2.55|  0.3916|    2.00 GB|   846,944|
|realplksr pixelshuffle 2x |    2.22|  0.4496|    0.43 GB| 7,368,908|
|realplksr dysample 2x     |    2.22|  0.4515|    0.43 GB| 7,369,747|
|atd_light  2x             |    1.09|  0.9143|    3.63 GB|   753,204|
|swinir_s  2x              |    1.08|  0.9270|    1.69 GB|   910,152|
|srformer_light  2x        |    1.08|  0.9298|    1.53 GB|   853,272|
|swinir_m  2x              |    0.71|  1.4047|    3.11 GB|11,752,487|
|hat_s  2x                 |    0.50|  1.9899|   10.84 GB| 9,473,471|
|hat_m  2x                 |    0.44|  2.2507|   11.52 GB|20,624,795|
|swinir_l  2x              |    0.42|  2.3695|    4.17 GB|27,976,131|
|srformer  2x              |    0.29|  3.4529|    3.86 GB|10,395,791|
|dat_2  2x                 |    0.28|  3.5261|    4.90 GB|11,064,419|
|atd  2x                   |    0.28|  3.6157|    7.93 GB|20,113,217|
|rgt_s  2x                 |    0.28|  3.6179|   17.58 GB|10,051,055|
|hat_l  2x                 |    0.23|  4.3380|   11.59 GB|40,698,863|
|rgt  2x                   |    0.21|  4.7637|   17.62 GB|13,217,831|
|drct  2x                  |    0.19|  5.2912|    7.01 GB|13,991,867|
|drct_l  2x                |    0.09| 10.5405|    7.13 GB|27,433,007|
|drct_xl  2x               |    0.08| 12.3303|    7.16 GB|31,913,387|
|tscunet  2x               |-       |-       |-       |-         |

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  1x     |  759.01|  0.0013|    0.07 GB|    43,203|
|ultracompact  1x          |  156.85|  0.0064|    0.17 GB|   299,523|
|spanplus_sts  1x          |  144.63|  0.0069|    0.39 GB|   680,155|
|spanplus_s  1x            |  139.63|  0.0072|    0.39 GB|   679,907|
|esrgan_lite  1x           |  100.00|  0.0100|    0.11 GB| 5,034,115|
|compact  1x               |   83.12|  0.0120|    0.17 GB|   595,459|
|spanplus_st  1x           |   62.14|  0.0161|    0.58 GB| 2,217,243|
|spanplus  1x              |   60.08|  0.0166|    0.58 GB| 2,216,867|
|span  1x                  |   59.66|  0.0168|    1.13 GB| 2,217,243|
|mosr_t  1x                |   38.76|  0.0258|    0.60 GB|   590,403|
|esrgan  1x                |   32.47|  0.0308|    0.23 GB|16,723,907|
|lmlt_tiny  1x             |   20.40|  0.0490|    0.44 GB|   236,415|
|scunet_aaf6aa  1x         |   15.38|  0.0650|    1.19 GB| 9,699,756|
|artcnn  1x                |   12.55|  0.0797|    0.58 GB| 3,825,123|
|lmlt_base  1x             |   11.85|  0.0844|    0.61 GB|   647,463|
|lmlt_large  1x            |    8.39|  0.1192|    0.85 GB| 1,261,263|
|mosr  1x                  |    6.63|  0.1509|    0.81 GB| 4,261,635|
|omnisr  1x                |    4.90|  0.2042|    1.35 GB|   779,411|
|hit_sir  1x               |    3.14|  0.3185|    1.97 GB|   767,195|
|hit_sng  1x               |    2.63|  0.3803|    1.98 GB| 1,007,715|
|plksr  1x                 |    2.57|  0.3886|    0.41 GB| 7,360,131|
|hit_srf  1x               |    2.56|  0.3904|    1.98 GB|   842,075|
|realplksr pixelshuffle 1x |    2.20|  0.4548|    0.41 GB| 7,363,715|
|realplksr dysample 1x     |    2.20|  0.4554|    0.41 GB| 7,363,757|
|atd_light  1x             |    1.09|  0.9177|    3.61 GB|   749,307|
|swinir_s  1x              |    1.08|  0.9238|    1.67 GB|   905,283|
|srformer_light  1x        |    1.05|  0.9563|    1.51 GB|   848,403|
|swinir_m  1x              |    0.71|  1.4013|    3.10 GB|11,604,775|
|hat_s  1x                 |    0.51|  1.9687|   10.82 GB| 9,325,759|
|hat_m  1x                 |    0.45|  2.2376|   11.50 GB|20,477,083|
|swinir_l  1x              |    0.42|  2.3701|    4.16 GB|27,976,131|
|srformer  1x              |    0.29|  3.4912|    3.84 GB|10,248,079|
|dat_2  1x                 |    0.28|  3.5173|    4.88 GB|10,916,707|
|atd  1x                   |    0.28|  3.6142|    7.91 GB|19,965,505|
|rgt_s  1x                 |    0.25|  4.0122|   17.56 GB| 9,903,343|
|hat_l  1x                 |    0.23|  4.3227|   11.57 GB|40,551,151|
|rgt  1x                   |    0.21|  4.7846|   17.60 GB|13,070,119|
|drct  1x                  |    0.19|  5.2934|    6.99 GB|13,844,155|
|drct_l  1x                |    0.09| 10.5699|    7.10 GB|27,285,295|
|drct_xl  1x               |    0.08| 12.5057|    7.14 GB|31,765,675|
|realcugan  1x             |-       |-       |-       |-         |
|tscunet  1x               |-       |-       |-       |-         |

## By Architecture

### artcnn
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|artcnn  4x                |   12.49|  0.0801|    0.69 GB| 3,864,048|
|artcnn  3x                |   12.53|  0.0798|    0.64 GB| 3,845,883|
|artcnn  2x                |   12.56|  0.0796|    0.60 GB| 3,832,908|
|artcnn  1x                |   12.55|  0.0797|    0.58 GB| 3,825,123|

### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd  4x                   |    0.28|  3.6309|    7.94 GB|20,260,929|
|atd  3x                   |    0.28|  3.6223|    7.98 GB|20,297,857|
|atd  2x                   |    0.28|  3.6157|    7.93 GB|20,113,217|
|atd  1x                   |    0.28|  3.6142|    7.91 GB|19,965,505|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd_light  4x             |    1.09|  0.9175|    3.72 GB|   768,792|
|atd_light  3x             |    1.09|  0.9153|    3.67 GB|   759,699|
|atd_light  2x             |    1.09|  0.9143|    3.63 GB|   753,204|
|atd_light  1x             |    1.09|  0.9177|    3.61 GB|   749,307|

### compact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|compact  4x               |   78.73|  0.0127|    0.27 GB|   621,424|
|compact  3x               |   81.85|  0.0122|    0.22 GB|   609,307|
|compact  2x               |   82.92|  0.0121|    0.19 GB|   600,652|
|compact  1x               |   83.12|  0.0120|    0.17 GB|   595,459|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|dat_2  4x                 |    0.28|  3.5412|    4.98 GB|11,212,131|
|dat_2  3x                 |    0.28|  3.5438|    4.93 GB|11,249,059|
|dat_2  2x                 |    0.28|  3.5261|    4.90 GB|11,064,419|
|dat_2  1x                 |    0.28|  3.5173|    4.88 GB|10,916,707|

### drct
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct  4x                  |    0.19|  5.2961|    7.09 GB|14,139,579|
|drct  3x                  |    0.19|  5.3189|    7.05 GB|14,176,507|
|drct  2x                  |    0.19|  5.2912|    7.01 GB|13,991,867|
|drct  1x                  |    0.19|  5.2934|    6.99 GB|13,844,155|

### drct_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_l  4x                |    0.09| 10.5712|    7.21 GB|27,580,719|
|drct_l  3x                |    0.09| 10.6748|    7.16 GB|27,617,647|
|drct_l  2x                |    0.09| 10.5405|    7.13 GB|27,433,007|
|drct_l  1x                |    0.09| 10.5699|    7.10 GB|27,285,295|

### drct_xl
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_xl  4x               |    0.08| 12.3598|    7.25 GB|32,061,099|
|drct_xl  3x               |    0.08| 12.3384|    7.20 GB|32,098,027|
|drct_xl  2x               |    0.08| 12.3303|    7.16 GB|31,913,387|
|drct_xl  1x               |    0.08| 12.5057|    7.14 GB|31,765,675|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan  4x                |    1.81|  0.5530|    2.53 GB|16,697,987|
|esrgan  3x                |    1.84|  0.5445|    1.46 GB|16,661,059|
|esrgan  2x                |    8.61|  0.1162|    0.69 GB|16,703,171|
|esrgan  1x                |   32.47|  0.0308|    0.23 GB|16,723,907|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan_lite  4x           |    5.94|  0.1684|    1.31 GB| 5,021,155|
|esrgan_lite  3x           |    6.25|  0.1599|    0.79 GB| 5,011,907|
|esrgan_lite  2x           |   28.69|  0.0349|    0.35 GB| 5,023,747|
|esrgan_lite  1x           |  100.00|  0.0100|    0.11 GB| 5,034,115|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_l  4x                 |    0.23|  4.3483|   11.68 GB|40,846,575|
|hat_l  3x                 |    0.23|  4.3344|   11.63 GB|40,883,503|
|hat_l  2x                 |    0.23|  4.3380|   11.59 GB|40,698,863|
|hat_l  1x                 |    0.23|  4.3227|   11.57 GB|40,551,151|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_m  4x                 |    0.44|  2.2666|   11.60 GB|20,772,507|
|hat_m  3x                 |    0.45|  2.2460|   11.55 GB|20,809,435|
|hat_m  2x                 |    0.44|  2.2507|   11.52 GB|20,624,795|
|hat_m  1x                 |    0.45|  2.2376|   11.50 GB|20,477,083|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_s  4x                 |    0.50|  2.0032|   10.92 GB| 9,621,183|
|hat_s  3x                 |    0.51|  1.9758|   10.87 GB| 9,658,111|
|hat_s  2x                 |    0.50|  1.9899|   10.84 GB| 9,473,471|
|hat_s  1x                 |    0.51|  1.9687|   10.82 GB| 9,325,759|

### hit_sir
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_sir  4x               |    3.14|  0.3185|    2.08 GB|   791,540|
|hit_sir  3x               |    3.14|  0.3181|    2.03 GB|   780,179|
|hit_sir  2x               |    3.15|  0.3177|    2.00 GB|   772,064|
|hit_sir  1x               |    3.14|  0.3185|    1.97 GB|   767,195|

### hit_sng
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_sng  4x               |    2.63|  0.3808|    2.08 GB| 1,032,060|
|hit_sng  3x               |    2.63|  0.3803|    2.03 GB| 1,020,699|
|hit_sng  2x               |    2.63|  0.3804|    2.00 GB| 1,012,584|
|hit_sng  1x               |    2.63|  0.3803|    1.98 GB| 1,007,715|

### hit_srf
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_srf  4x               |    2.56|  0.3910|    2.08 GB|   866,420|
|hit_srf  3x               |    2.56|  0.3899|    2.03 GB|   855,059|
|hit_srf  2x               |    2.55|  0.3916|    2.00 GB|   846,944|
|hit_srf  1x               |    2.56|  0.3904|    1.98 GB|   842,075|

### lmlt_base
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|lmlt_base  4x             |   11.79|  0.0848|    0.72 GB|   671,808|
|lmlt_base  3x             |   11.81|  0.0847|    0.67 GB|   660,447|
|lmlt_base  2x             |   11.84|  0.0844|    0.63 GB|   652,332|
|lmlt_base  1x             |   11.85|  0.0844|    0.61 GB|   647,463|

### lmlt_large
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|lmlt_large  4x            |    8.37|  0.1194|    0.95 GB| 1,295,328|
|lmlt_large  3x            |    8.40|  0.1190|    0.90 GB| 1,279,431|
|lmlt_large  2x            |    8.39|  0.1192|    0.87 GB| 1,268,076|
|lmlt_large  1x            |    8.39|  0.1192|    0.85 GB| 1,261,263|

### lmlt_tiny
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|lmlt_tiny  4x             |   20.24|  0.0494|    0.54 GB|   251,040|
|lmlt_tiny  3x             |   20.47|  0.0489|    0.49 GB|   244,215|
|lmlt_tiny  2x             |   20.34|  0.0492|    0.46 GB|   239,340|
|lmlt_tiny  1x             |   20.40|  0.0490|    0.44 GB|   236,415|

### mosr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|mosr  4x                  |    6.60|  0.1515|    0.91 GB| 4,287,600|
|mosr  3x                  |    6.62|  0.1510|    0.86 GB| 4,275,483|
|mosr  2x                  |    6.63|  0.1508|    0.83 GB| 4,266,828|
|mosr  1x                  |    6.63|  0.1509|    0.81 GB| 4,261,635|

### mosr_t
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|mosr_t  4x                |   38.30|  0.0261|    0.70 GB|   609,888|
|mosr_t  3x                |   38.68|  0.0259|    0.65 GB|   600,795|
|mosr_t  2x                |   38.76|  0.0258|    0.62 GB|   594,300|
|mosr_t  1x                |   38.76|  0.0258|    0.60 GB|   590,403|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|omnisr  4x                |    4.88|  0.2048|    1.45 GB|   805,376|
|omnisr  3x                |    4.89|  0.2046|    1.40 GB|   793,259|
|omnisr  2x                |    4.89|  0.2044|    1.37 GB|   784,604|
|omnisr  1x                |    4.90|  0.2042|    1.35 GB|   779,411|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|plksr  4x                 |    2.57|  0.3888|    0.52 GB| 7,386,096|
|plksr  3x                 |    2.59|  0.3868|    0.47 GB| 7,373,979|
|plksr  2x                 |    2.58|  0.3877|    0.43 GB| 7,365,324|
|plksr  1x                 |    2.57|  0.3886|    0.41 GB| 7,360,131|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realcugan  4x             |   26.87|  0.0372|    1.93 GB| 1,406,812|
|realcugan  3x             |   16.40|  0.0610|    3.43 GB| 1,286,326|
|realcugan  2x             |   34.62|  0.0289|    1.54 GB| 1,284,598|
|realcugan  1x             |-       |-       |-       |-         |

### realplksr dysample
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr dysample 4x     |    2.17|  0.4609|    1.43 GB| 7,402,243|
|realplksr dysample 3x     |    2.21|  0.4526|    0.56 GB| 7,380,617|
|realplksr dysample 2x     |    2.22|  0.4515|    0.43 GB| 7,369,747|
|realplksr dysample 1x     |    2.20|  0.4554|    0.41 GB| 7,363,757|

### realplksr pixelshuffle
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr pixelshuffle 4x |    2.23|  0.4490|    0.52 GB| 7,389,680|
|realplksr pixelshuffle 3x |    2.24|  0.4470|    0.47 GB| 7,377,563|
|realplksr pixelshuffle 2x |    2.22|  0.4496|    0.43 GB| 7,368,908|
|realplksr pixelshuffle 1x |    2.20|  0.4548|    0.41 GB| 7,363,715|

### rgt
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt  4x                   |    0.20|  4.9803|   17.70 GB|13,365,543|
|rgt  3x                   |    0.21|  4.8299|   17.65 GB|13,402,471|
|rgt  2x                   |    0.21|  4.7637|   17.62 GB|13,217,831|
|rgt  1x                   |    0.21|  4.7846|   17.60 GB|13,070,119|

### rgt_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt_s  4x                 |    0.25|  4.0295|   17.66 GB|10,198,767|
|rgt_s  3x                 |    0.25|  3.9464|   17.61 GB|10,235,695|
|rgt_s  2x                 |    0.28|  3.6179|   17.58 GB|10,051,055|
|rgt_s  1x                 |    0.25|  4.0122|   17.56 GB| 9,903,343|

### scunet_aaf6aa
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|scunet_aaf6aa  4x         |    5.65|  0.1770|    3.58 GB|15,207,468|
|scunet_aaf6aa  3x         |-       |-       |-       |-         |
|scunet_aaf6aa  2x         |    7.03|  0.1422|    1.46 GB|15,170,540|
|scunet_aaf6aa  1x         |   15.38|  0.0650|    1.19 GB| 9,699,756|

### span
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|span  4x                  |   58.73|  0.0170|    1.23 GB| 2,236,728|
|span  3x                  |   59.07|  0.0169|    1.19 GB| 2,227,635|
|span  2x                  |   61.21|  0.0163|    1.15 GB| 2,221,140|
|span  1x                  |   59.66|  0.0168|    1.13 GB| 2,217,243|

### spanplus
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus  4x              |   40.62|  0.0246|    1.43 GB| 2,228,507|
|spanplus  3x              |   48.03|  0.0208|    0.81 GB| 2,223,075|
|spanplus  2x              |   56.07|  0.0178|    0.60 GB| 2,219,195|
|spanplus  1x              |   60.08|  0.0166|    0.58 GB| 2,216,867|

### spanplus_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_s  4x            |   68.39|  0.0146|    1.09 GB|   687,707|
|spanplus_s  3x            |   86.29|  0.0116|    0.64 GB|   684,067|
|spanplus_s  2x            |  112.91|  0.0089|    0.41 GB|   681,467|
|spanplus_s  1x            |  139.63|  0.0072|    0.39 GB|   679,907|

### spanplus_st
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_st  4x           |   58.62|  0.0171|    0.68 GB| 2,236,728|
|spanplus_st  3x           |   62.35|  0.0160|    0.63 GB| 2,227,635|
|spanplus_st  2x           |   62.76|  0.0159|    0.60 GB| 2,221,140|
|spanplus_st  1x           |   62.14|  0.0161|    0.58 GB| 2,217,243|

### spanplus_sts
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_sts  4x          |  139.90|  0.0071|    0.49 GB|   693,160|
|spanplus_sts  3x          |  141.55|  0.0071|    0.44 GB|   687,091|
|spanplus_sts  2x          |  146.80|  0.0068|    0.41 GB|   682,756|
|spanplus_sts  1x          |  144.63|  0.0069|    0.39 GB|   680,155|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer  4x              |    0.28|  3.5527|    3.95 GB|10,543,503|
|srformer  3x              |    0.29|  3.4659|    3.90 GB|10,580,431|
|srformer  2x              |    0.29|  3.4529|    3.86 GB|10,395,791|
|srformer  1x              |    0.29|  3.4912|    3.84 GB|10,248,079|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer_light  4x        |    1.08|  0.9259|    1.61 GB|   872,748|
|srformer_light  3x        |    1.08|  0.9301|    1.56 GB|   861,387|
|srformer_light  2x        |    1.08|  0.9298|    1.53 GB|   853,272|
|srformer_light  1x        |    1.05|  0.9563|    1.51 GB|   848,403|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  4x     |  560.54|  0.0018|    0.23 GB|    52,968|
|superultracompact  3x     |  737.47|  0.0014|    0.14 GB|    48,411|
|superultracompact  2x     |  788.64|  0.0013|    0.09 GB|    45,156|
|superultracompact  1x     |  759.01|  0.0013|    0.07 GB|    43,203|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_l  4x              |    0.42|  2.3909|    4.25 GB|28,013,059|
|swinir_l  3x              |-       |-       |-       |-         |
|swinir_l  2x              |    0.42|  2.3695|    4.17 GB|27,976,131|
|swinir_l  1x              |    0.42|  2.3701|    4.16 GB|27,976,131|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_m  4x              |    0.70|  1.4261|    3.19 GB|11,900,199|
|swinir_m  3x              |    0.71|  1.4176|    3.12 GB|11,937,127|
|swinir_m  2x              |    0.71|  1.4047|    3.11 GB|11,752,487|
|swinir_m  1x              |    0.71|  1.4013|    3.10 GB|11,604,775|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_s  4x              |    1.07|  0.9325|    1.78 GB|   929,628|
|swinir_s  3x              |    1.09|  0.9170|    1.73 GB|   918,267|
|swinir_s  2x              |    1.08|  0.9270|    1.69 GB|   910,152|
|swinir_s  1x              |    1.08|  0.9238|    1.67 GB|   905,283|

### tscunet
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|tscunet  4x               |-       |-       |-       |-         |
|tscunet  3x               |-       |-       |-       |-         |
|tscunet  2x               |-       |-       |-       |-         |
|tscunet  1x               |-       |-       |-       |-         |

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|ultracompact  4x          |  141.72|  0.0071|    0.27 GB|   325,488|
|ultracompact  3x          |  152.99|  0.0065|    0.22 GB|   313,371|
|ultracompact  2x          |  156.10|  0.0064|    0.19 GB|   304,716|
|ultracompact  1x          |  156.85|  0.0064|    0.17 GB|   299,523|