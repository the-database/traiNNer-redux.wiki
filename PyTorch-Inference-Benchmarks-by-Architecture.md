All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

## By Scale

### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  4x     |  553.41|  0.0018|    0.23 GB|    52,968|
|ultracompact  4x          |  139.59|  0.0072|    0.27 GB|   325,488|
|spanplus_sts  4x          |  138.48|  0.0072|    0.49 GB|   693,160|
|compact  4x               |   77.53|  0.0129|    0.27 GB|   621,424|
|spanplus_st  4x           |   60.19|  0.0166|    0.68 GB| 2,236,728|
|span  4x                  |   58.11|  0.0172|    1.23 GB| 2,236,728|
|spanplus_s  4x            |   53.51|  0.0187|    1.09 GB|   687,707|
|spanplus  4x              |   38.20|  0.0262|    1.41 GB| 2,228,507|
|realcugan  4x             |   26.44|  0.0378|    1.93 GB| 1,406,812|
|hit_sir  4x               |    5.20|  0.1924|    1.34 GB|   791,540|
|esrgan_lite  4x           |    5.06|  0.1976|    1.31 GB| 5,021,155|
|omnisr  4x                |    4.81|  0.2080|    1.45 GB|   805,376|
|hit_srf  4x               |    4.06|  0.2465|    1.40 GB|   866,420|
|hit_sng  4x               |    4.02|  0.2485|    1.40 GB| 1,032,060|
|plksr  4x                 |    2.62|  0.3814|    0.51 GB| 5,551,088|
|realplksr pixelshuffle  4x|    2.18|  0.4585|    0.52 GB| 7,389,680|
|realplksr dysample  4x    |    2.12|  0.4720|    1.43 GB| 7,402,243|
|esrgan  4x                |    1.53|  0.6536|    2.53 GB|16,697,987|
|swinir_s  4x              |    1.08|  0.9223|    1.78 GB|   929,628|
|atd_light  4x             |    1.07|  0.9386|    3.72 GB|   768,792|
|srformer_light  4x        |    1.06|  0.9427|    1.61 GB|   872,748|
|swinir_m  4x              |    0.68|  1.4632|    3.19 GB|11,900,199|
|hat_s  4x                 |    0.48|  2.0881|   10.92 GB| 9,621,183|
|hat_m  4x                 |    0.43|  2.3472|   11.60 GB|20,772,507|
|swinir_l  4x              |    0.38|  2.6566|    4.25 GB|28,013,059|
|srformer  4x              |    0.28|  3.6177|    3.95 GB|10,543,503|
|dat_2  4x                 |    0.27|  3.7232|    4.98 GB|11,212,131|
|atd  4x                   |    0.26|  3.7941|    7.94 GB|20,260,929|
|hat_l  4x                 |    0.22|  4.5034|   11.68 GB|40,846,575|
|drct  4x                  |    0.18|  5.7014|    7.09 GB|14,139,579|
|rgt_s  4x                 |    0.16|  6.3184|   17.66 GB|10,198,767|
|rgt  4x                   |    0.15|  6.6294|   17.70 GB|13,365,543|
|drct_l  4x                |    0.09| 11.4042|    7.21 GB|27,580,719|
|drct_xl  4x               |    0.08| 13.2717|    7.25 GB|32,061,099|
|realplksr conv  4x        |-       |-       |-       |-         |

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  3x     |  728.32|  0.0014|    0.14 GB|    48,411|
|ultracompact  3x          |  150.22|  0.0067|    0.22 GB|   313,371|
|spanplus_sts  3x          |  144.97|  0.0069|    0.44 GB|   687,091|
|compact  3x               |   80.37|  0.0124|    0.22 GB|   609,307|
|spanplus_s  3x            |   70.07|  0.0143|    0.64 GB|   684,067|
|spanplus_st  3x           |   61.18|  0.0163|    0.63 GB| 2,227,635|
|span  3x                  |   55.87|  0.0179|    1.19 GB| 2,227,635|
|spanplus  3x              |   44.50|  0.0225|    0.83 GB| 2,223,075|
|realcugan  3x             |   16.14|  0.0620|    3.43 GB| 1,286,326|
|hit_sir  3x               |    5.22|  0.1916|    1.37 GB|   780,179|
|esrgan_lite  3x           |    5.12|  0.1955|    0.79 GB| 5,011,907|
|omnisr  3x                |    4.83|  0.2072|    1.40 GB|   793,259|
|hit_srf  3x               |    4.08|  0.2453|    1.35 GB|   855,059|
|hit_sng  3x               |    3.91|  0.2558|    1.35 GB| 1,020,699|
|plksr  3x                 |    2.63|  0.3806|    0.46 GB| 5,538,971|
|realplksr pixelshuffle  3x|    2.20|  0.4548|    0.47 GB| 7,377,563|
|realplksr dysample  3x    |    2.17|  0.4613|    0.56 GB| 7,380,617|
|esrgan  3x                |    1.53|  0.6523|    1.46 GB|16,661,059|
|swinir_s  3x              |    1.08|  0.9253|    1.73 GB|   918,267|
|atd_light  3x             |    1.07|  0.9364|    3.67 GB|   759,699|
|srformer_light  3x        |    1.06|  0.9397|    1.56 GB|   861,387|
|swinir_m  3x              |    0.69|  1.4551|    3.12 GB|11,937,127|
|hat_s  3x                 |    0.49|  2.0575|   10.87 GB| 9,658,111|
|hat_m  3x                 |    0.43|  2.3203|   11.55 GB|20,809,435|
|srformer  3x              |    0.28|  3.6185|    3.90 GB|10,580,431|
|dat_2  3x                 |    0.27|  3.6985|    4.93 GB|11,249,059|
|atd  3x                   |    0.26|  3.7879|    7.98 GB|20,297,857|
|hat_l  3x                 |    0.22|  4.4706|   11.63 GB|40,883,503|
|drct  3x                  |    0.18|  5.7119|    7.05 GB|14,176,507|
|rgt_s  3x                 |    0.16|  6.2270|   17.61 GB|10,235,695|
|rgt  3x                   |    0.15|  6.6756|   17.65 GB|13,402,471|
|drct_l  3x                |    0.09| 11.3930|    7.16 GB|27,617,647|
|drct_xl  3x               |    0.08| 13.3126|    7.20 GB|32,098,027|
|swinir_l  3x              |-       |-       |-       |-         |
|realplksr conv  3x        |-       |-       |-       |-         |

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  2x     |  779.58|  0.0013|    0.09 GB|    45,156|
|ultracompact  2x          |  153.02|  0.0065|    0.19 GB|   304,716|
|spanplus_sts  2x          |  136.45|  0.0073|    0.41 GB|   682,756|
|spanplus_s  2x            |   81.55|  0.0123|    0.41 GB|   681,467|
|compact  2x               |   81.31|  0.0123|    0.19 GB|   600,652|
|spanplus_st  2x           |   61.18|  0.0163|    0.60 GB| 2,221,140|
|span  2x                  |   58.14|  0.0172|    1.15 GB| 2,221,140|
|spanplus  2x              |   51.38|  0.0195|    0.60 GB| 2,219,195|
|realcugan  2x             |   34.10|  0.0293|    1.54 GB| 1,284,598|
|esrgan_lite  2x           |   26.02|  0.0384|    0.35 GB| 5,023,747|
|esrgan  2x                |    7.69|  0.1301|    0.69 GB|16,703,171|
|hit_sir  2x               |    5.14|  0.1947|    1.33 GB|   772,064|
|omnisr  2x                |    4.82|  0.2075|    1.37 GB|   784,604|
|hit_srf  2x               |    4.08|  0.2453|    1.32 GB|   846,944|
|hit_sng  2x               |    4.03|  0.2483|    1.32 GB| 1,012,584|
|plksr  2x                 |    2.63|  0.3805|    0.43 GB| 5,530,316|
|realplksr pixelshuffle  2x|    2.20|  0.4548|    0.43 GB| 7,368,908|
|realplksr dysample  2x    |    2.18|  0.4592|    0.43 GB| 7,369,747|
|swinir_s  2x              |    1.08|  0.9291|    1.69 GB|   910,152|
|atd_light  2x             |    1.07|  0.9340|    3.63 GB|   753,204|
|srformer_light  2x        |    1.07|  0.9376|    1.53 GB|   853,272|
|swinir_m  2x              |    0.69|  1.4418|    3.11 GB|11,752,487|
|hat_s  2x                 |    0.48|  2.0712|   10.84 GB| 9,473,471|
|hat_m  2x                 |    0.43|  2.3451|   11.52 GB|20,624,795|
|swinir_l  2x              |    0.38|  2.6393|    4.17 GB|27,976,131|
|srformer  2x              |    0.28|  3.6121|    3.86 GB|10,395,791|
|dat_2  2x                 |    0.27|  3.7095|    4.90 GB|11,064,419|
|atd  2x                   |    0.26|  3.7893|    7.93 GB|20,113,217|
|hat_l  2x                 |    0.22|  4.4992|   11.59 GB|40,698,863|
|rgt  2x                   |    0.20|  4.9603|   17.62 GB|13,217,831|
|rgt_s  2x                 |    0.18|  5.6404|   17.58 GB|10,051,055|
|drct  2x                  |    0.17|  5.7328|    7.01 GB|13,991,867|
|drct_l  2x                |    0.09| 11.3614|    7.13 GB|27,433,007|
|drct_xl  2x               |    0.07| 13.3465|    7.16 GB|31,913,387|
|realplksr conv  2x        |-       |-       |-       |-         |

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  1x     |  741.45|  0.0013|    0.07 GB|    43,203|
|ultracompact  1x          |  154.14|  0.0065|    0.17 GB|   299,523|
|spanplus_sts  1x          |  143.14|  0.0070|    0.39 GB|   680,155|
|spanplus_s  1x            |  106.38|  0.0094|    0.39 GB|   679,907|
|esrgan_lite  1x           |   93.17|  0.0107|    0.11 GB| 5,034,115|
|compact  1x               |   81.89|  0.0122|    0.17 GB|   595,459|
|spanplus_st  1x           |   61.39|  0.0163|    0.58 GB| 2,217,243|
|spanplus  1x              |   56.65|  0.0177|    0.58 GB| 2,216,867|
|span  1x                  |   54.91|  0.0182|    1.13 GB| 2,217,243|
|esrgan  1x                |   31.69|  0.0316|    0.23 GB|16,723,907|
|hit_sir  1x               |    5.22|  0.1916|    1.30 GB|   767,195|
|omnisr  1x                |    4.83|  0.2071|    1.35 GB|   779,411|
|hit_srf  1x               |    4.04|  0.2477|    1.29 GB|   842,075|
|hit_sng  1x               |    3.99|  0.2509|    1.30 GB| 1,007,715|
|plksr  1x                 |    2.62|  0.3814|    0.41 GB| 5,525,123|
|realplksr pixelshuffle  1x|    2.17|  0.4605|    0.41 GB| 7,363,715|
|realplksr conv  1x        |    2.17|  0.4610|    0.41 GB| 7,363,715|
|realplksr dysample  1x    |    2.15|  0.4644|    0.41 GB| 7,363,757|
|swinir_s  1x              |    1.07|  0.9344|    1.67 GB|   905,283|
|atd_light  1x             |    1.06|  0.9397|    3.61 GB|   749,307|
|srformer_light  1x        |    1.06|  0.9432|    1.51 GB|   848,403|
|swinir_m  1x              |    0.68|  1.4810|    3.10 GB|11,604,775|
|hat_s  1x                 |    0.49|  2.0504|   10.82 GB| 9,325,759|
|hat_m  1x                 |    0.43|  2.3109|   11.50 GB|20,477,083|
|swinir_l  1x              |    0.38|  2.6351|    4.16 GB|27,976,131|
|srformer  1x              |    0.28|  3.6083|    3.84 GB|10,248,079|
|dat_2  1x                 |    0.27|  3.7186|    4.88 GB|10,916,707|
|atd  1x                   |    0.26|  3.7824|    7.91 GB|19,965,505|
|hat_l  1x                 |    0.22|  4.4594|   11.57 GB|40,551,151|
|drct  1x                  |    0.18|  5.6933|    6.99 GB|13,844,155|
|rgt_s  1x                 |    0.16|  6.1782|   17.56 GB| 9,903,343|
|rgt  1x                   |    0.15|  6.7419|   17.60 GB|13,070,119|
|drct_l  1x                |    0.09| 11.3448|    7.11 GB|27,285,295|
|drct_xl  1x               |    0.08| 13.2185|    7.14 GB|31,765,675|
|realcugan  1x             |-       |-       |-       |-         |

## By Architecture

### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd  4x                   |    0.26|  3.7941|    7.94 GB|20,260,929|
|atd  3x                   |    0.26|  3.7879|    7.98 GB|20,297,857|
|atd  2x                   |    0.26|  3.7893|    7.93 GB|20,113,217|
|atd  1x                   |    0.26|  3.7824|    7.91 GB|19,965,505|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd_light  4x             |    1.07|  0.9386|    3.72 GB|   768,792|
|atd_light  3x             |    1.07|  0.9364|    3.67 GB|   759,699|
|atd_light  2x             |    1.07|  0.9340|    3.63 GB|   753,204|
|atd_light  1x             |    1.06|  0.9397|    3.61 GB|   749,307|

### compact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|compact  4x               |   77.53|  0.0129|    0.27 GB|   621,424|
|compact  3x               |   80.37|  0.0124|    0.22 GB|   609,307|
|compact  2x               |   81.31|  0.0123|    0.19 GB|   600,652|
|compact  1x               |   81.89|  0.0122|    0.17 GB|   595,459|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|dat_2  4x                 |    0.27|  3.7232|    4.98 GB|11,212,131|
|dat_2  3x                 |    0.27|  3.6985|    4.93 GB|11,249,059|
|dat_2  2x                 |    0.27|  3.7095|    4.90 GB|11,064,419|
|dat_2  1x                 |    0.27|  3.7186|    4.88 GB|10,916,707|

### drct
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct  4x                  |    0.18|  5.7014|    7.09 GB|14,139,579|
|drct  3x                  |    0.18|  5.7119|    7.05 GB|14,176,507|
|drct  2x                  |    0.17|  5.7328|    7.01 GB|13,991,867|
|drct  1x                  |    0.18|  5.6933|    6.99 GB|13,844,155|

### drct_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_l  4x                |    0.09| 11.4042|    7.21 GB|27,580,719|
|drct_l  3x                |    0.09| 11.3930|    7.16 GB|27,617,647|
|drct_l  2x                |    0.09| 11.3614|    7.13 GB|27,433,007|
|drct_l  1x                |    0.09| 11.3448|    7.11 GB|27,285,295|

### drct_xl
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_xl  4x               |    0.08| 13.2717|    7.25 GB|32,061,099|
|drct_xl  3x               |    0.08| 13.3126|    7.20 GB|32,098,027|
|drct_xl  2x               |    0.07| 13.3465|    7.16 GB|31,913,387|
|drct_xl  1x               |    0.08| 13.2185|    7.14 GB|31,765,675|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan  4x                |    1.53|  0.6536|    2.53 GB|16,697,987|
|esrgan  3x                |    1.53|  0.6523|    1.46 GB|16,661,059|
|esrgan  2x                |    7.69|  0.1301|    0.69 GB|16,703,171|
|esrgan  1x                |   31.69|  0.0316|    0.23 GB|16,723,907|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan_lite  4x           |    5.06|  0.1976|    1.31 GB| 5,021,155|
|esrgan_lite  3x           |    5.12|  0.1955|    0.79 GB| 5,011,907|
|esrgan_lite  2x           |   26.02|  0.0384|    0.35 GB| 5,023,747|
|esrgan_lite  1x           |   93.17|  0.0107|    0.11 GB| 5,034,115|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_l  4x                 |    0.22|  4.5034|   11.68 GB|40,846,575|
|hat_l  3x                 |    0.22|  4.4706|   11.63 GB|40,883,503|
|hat_l  2x                 |    0.22|  4.4992|   11.59 GB|40,698,863|
|hat_l  1x                 |    0.22|  4.4594|   11.57 GB|40,551,151|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_m  4x                 |    0.43|  2.3472|   11.60 GB|20,772,507|
|hat_m  3x                 |    0.43|  2.3203|   11.55 GB|20,809,435|
|hat_m  2x                 |    0.43|  2.3451|   11.52 GB|20,624,795|
|hat_m  1x                 |    0.43|  2.3109|   11.50 GB|20,477,083|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_s  4x                 |    0.48|  2.0881|   10.92 GB| 9,621,183|
|hat_s  3x                 |    0.49|  2.0575|   10.87 GB| 9,658,111|
|hat_s  2x                 |    0.48|  2.0712|   10.84 GB| 9,473,471|
|hat_s  1x                 |    0.49|  2.0504|   10.82 GB| 9,325,759|

### hit_sir
640x480 3 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_sir  4x               |    5.20|  0.1924|    1.34 GB|   791,540|
|hit_sir  3x               |    5.22|  0.1916|    1.37 GB|   780,179|
|hit_sir  2x               |    5.14|  0.1947|    1.33 GB|   772,064|
|hit_sir  1x               |    5.22|  0.1916|    1.30 GB|   767,195|

### hit_sng
640x480 3 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_sng  4x               |    4.02|  0.2485|    1.40 GB| 1,032,060|
|hit_sng  3x               |    3.91|  0.2558|    1.35 GB| 1,020,699|
|hit_sng  2x               |    4.03|  0.2483|    1.32 GB| 1,012,584|
|hit_sng  1x               |    3.99|  0.2509|    1.30 GB| 1,007,715|

### hit_srf
640x480 3 channel input, bf16, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hit_srf  4x               |    4.06|  0.2465|    1.40 GB|   866,420|
|hit_srf  3x               |    4.08|  0.2453|    1.35 GB|   855,059|
|hit_srf  2x               |    4.08|  0.2453|    1.32 GB|   846,944|
|hit_srf  1x               |    4.04|  0.2477|    1.29 GB|   842,075|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|omnisr  4x                |    4.81|  0.2080|    1.45 GB|   805,376|
|omnisr  3x                |    4.83|  0.2072|    1.40 GB|   793,259|
|omnisr  2x                |    4.82|  0.2075|    1.37 GB|   784,604|
|omnisr  1x                |    4.83|  0.2071|    1.35 GB|   779,411|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|plksr  4x                 |    2.62|  0.3814|    0.51 GB| 5,551,088|
|plksr  3x                 |    2.63|  0.3806|    0.46 GB| 5,538,971|
|plksr  2x                 |    2.63|  0.3805|    0.43 GB| 5,530,316|
|plksr  1x                 |    2.62|  0.3814|    0.41 GB| 5,525,123|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realcugan  4x             |   26.44|  0.0378|    1.93 GB| 1,406,812|
|realcugan  3x             |   16.14|  0.0620|    3.43 GB| 1,286,326|
|realcugan  2x             |   34.10|  0.0293|    1.54 GB| 1,284,598|
|realcugan  1x             |-       |-       |-       |-         |

### realplksr conv
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr conv  4x        |-       |-       |-       |-         |
|realplksr conv  3x        |-       |-       |-       |-         |
|realplksr conv  2x        |-       |-       |-       |-         |
|realplksr conv  1x        |    2.17|  0.4610|    0.41 GB| 7,363,715|

### realplksr dysample
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr dysample  4x    |    2.12|  0.4720|    1.43 GB| 7,402,243|
|realplksr dysample  3x    |    2.17|  0.4613|    0.56 GB| 7,380,617|
|realplksr dysample  2x    |    2.18|  0.4592|    0.43 GB| 7,369,747|
|realplksr dysample  1x    |    2.15|  0.4644|    0.41 GB| 7,363,757|

### realplksr pixelshuffle
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr pixelshuffle  4x|    2.18|  0.4585|    0.52 GB| 7,389,680|
|realplksr pixelshuffle  3x|    2.20|  0.4548|    0.47 GB| 7,377,563|
|realplksr pixelshuffle  2x|    2.20|  0.4548|    0.43 GB| 7,368,908|
|realplksr pixelshuffle  1x|    2.17|  0.4605|    0.41 GB| 7,363,715|

### rgt
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt  4x                   |    0.15|  6.6294|   17.70 GB|13,365,543|
|rgt  3x                   |    0.15|  6.6756|   17.65 GB|13,402,471|
|rgt  2x                   |    0.20|  4.9603|   17.62 GB|13,217,831|
|rgt  1x                   |    0.15|  6.7419|   17.60 GB|13,070,119|

### rgt_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt_s  4x                 |    0.16|  6.3184|   17.66 GB|10,198,767|
|rgt_s  3x                 |    0.16|  6.2270|   17.61 GB|10,235,695|
|rgt_s  2x                 |    0.18|  5.6404|   17.58 GB|10,051,055|
|rgt_s  1x                 |    0.16|  6.1782|   17.56 GB| 9,903,343|

### span
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|span  4x                  |   58.11|  0.0172|    1.23 GB| 2,236,728|
|span  3x                  |   55.87|  0.0179|    1.19 GB| 2,227,635|
|span  2x                  |   58.14|  0.0172|    1.15 GB| 2,221,140|
|span  1x                  |   54.91|  0.0182|    1.13 GB| 2,217,243|

### spanplus
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus  4x              |   38.20|  0.0262|    1.41 GB| 2,228,507|
|spanplus  3x              |   44.50|  0.0225|    0.83 GB| 2,223,075|
|spanplus  2x              |   51.38|  0.0195|    0.60 GB| 2,219,195|
|spanplus  1x              |   56.65|  0.0177|    0.58 GB| 2,216,867|

### spanplus_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_s  4x            |   53.51|  0.0187|    1.09 GB|   687,707|
|spanplus_s  3x            |   70.07|  0.0143|    0.64 GB|   684,067|
|spanplus_s  2x            |   81.55|  0.0123|    0.41 GB|   681,467|
|spanplus_s  1x            |  106.38|  0.0094|    0.39 GB|   679,907|

### spanplus_st
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_st  4x           |   60.19|  0.0166|    0.68 GB| 2,236,728|
|spanplus_st  3x           |   61.18|  0.0163|    0.63 GB| 2,227,635|
|spanplus_st  2x           |   61.18|  0.0163|    0.60 GB| 2,221,140|
|spanplus_st  1x           |   61.39|  0.0163|    0.58 GB| 2,217,243|

### spanplus_sts
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_sts  4x          |  138.48|  0.0072|    0.49 GB|   693,160|
|spanplus_sts  3x          |  144.97|  0.0069|    0.44 GB|   687,091|
|spanplus_sts  2x          |  136.45|  0.0073|    0.41 GB|   682,756|
|spanplus_sts  1x          |  143.14|  0.0070|    0.39 GB|   680,155|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer  4x              |    0.28|  3.6177|    3.95 GB|10,543,503|
|srformer  3x              |    0.28|  3.6185|    3.90 GB|10,580,431|
|srformer  2x              |    0.28|  3.6121|    3.86 GB|10,395,791|
|srformer  1x              |    0.28|  3.6083|    3.84 GB|10,248,079|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer_light  4x        |    1.06|  0.9427|    1.61 GB|   872,748|
|srformer_light  3x        |    1.06|  0.9397|    1.56 GB|   861,387|
|srformer_light  2x        |    1.07|  0.9376|    1.53 GB|   853,272|
|srformer_light  1x        |    1.06|  0.9432|    1.51 GB|   848,403|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact  4x     |  553.41|  0.0018|    0.23 GB|    52,968|
|superultracompact  3x     |  728.32|  0.0014|    0.14 GB|    48,411|
|superultracompact  2x     |  779.58|  0.0013|    0.09 GB|    45,156|
|superultracompact  1x     |  741.45|  0.0013|    0.07 GB|    43,203|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_l  4x              |    0.38|  2.6566|    4.25 GB|28,013,059|
|swinir_l  3x              |-       |-       |-       |-         |
|swinir_l  2x              |    0.38|  2.6393|    4.17 GB|27,976,131|
|swinir_l  1x              |    0.38|  2.6351|    4.16 GB|27,976,131|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_m  4x              |    0.68|  1.4632|    3.19 GB|11,900,199|
|swinir_m  3x              |    0.69|  1.4551|    3.12 GB|11,937,127|
|swinir_m  2x              |    0.69|  1.4418|    3.11 GB|11,752,487|
|swinir_m  1x              |    0.68|  1.4810|    3.10 GB|11,604,775|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_s  4x              |    1.08|  0.9223|    1.78 GB|   929,628|
|swinir_s  3x              |    1.08|  0.9253|    1.73 GB|   918,267|
|swinir_s  2x              |    1.08|  0.9291|    1.69 GB|   910,152|
|swinir_s  1x              |    1.07|  0.9344|    1.67 GB|   905,283|

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|ultracompact  4x          |  139.59|  0.0072|    0.27 GB|   325,488|
|ultracompact  3x          |  150.22|  0.0067|    0.22 GB|   313,371|
|ultracompact  2x          |  153.02|  0.0065|    0.19 GB|   304,716|
|ultracompact  1x          |  154.14|  0.0065|    0.17 GB|   299,523|