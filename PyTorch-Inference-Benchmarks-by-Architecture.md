All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage will be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

## By Scale

### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  551.50|  0.0018|    0.23 GB|    52,968|
|ultracompact 4x      |  139.99|  0.0071|    0.27 GB|   325,488|
|spanplus_sts 4x      |  135.79|  0.0074|    0.49 GB|   693,160|
|compact 4x           |   77.36|  0.0129|    0.27 GB|   621,424|
|spanplus_st 4x       |   59.86|  0.0167|    0.68 GB| 2,236,728|
|span 4x              |   59.66|  0.0168|    1.23 GB| 2,236,728|
|spanplus_s 4x        |   54.13|  0.0185|    1.09 GB|   687,707|
|spanplus 4x          |   38.28|  0.0261|    1.41 GB| 2,228,507|
|realcugan 4x         |   26.42|  0.0379|    1.93 GB| 1,406,812|
|esrgan_lite 4x       |    5.91|  0.1693|    1.31 GB| 5,021,155|
|omnisr 4x            |    4.81|  0.2081|    1.45 GB|   805,376|
|plksr 4x             |    2.62|  0.3816|    0.51 GB| 5,551,088|
|realplksr 4x         |    2.20|  0.4549|    0.52 GB| 7,389,680|
|esrgan 4x            |    1.84|  0.5438|    2.53 GB|16,697,987|
|swinir_s 4x          |    1.07|  0.9364|    1.78 GB|   929,628|
|atd_light 4x         |    1.06|  0.9401|    3.72 GB|   768,792|
|srformer_light 4x    |    1.05|  0.9486|    1.61 GB|   872,748|
|swinir_m 4x          |    0.68|  1.4674|    3.19 GB|11,900,199|
|hat_s 4x             |    0.48|  2.0885|   10.92 GB| 9,621,183|
|hat_m 4x             |    0.43|  2.3511|   11.60 GB|20,772,507|
|swinir_l 4x          |    0.37|  2.6711|    4.25 GB|28,013,059|
|srformer 4x          |    0.27|  3.6675|    3.95 GB|10,543,503|
|dat_2 4x             |    0.27|  3.7707|    4.98 GB|11,212,131|
|atd 4x               |    0.26|  3.7942|    7.94 GB|20,260,929|
|rgt_s 4x             |    0.26|  3.8104|   17.66 GB|10,198,767|
|hat_l 4x             |    0.22|  4.5012|   11.68 GB|40,846,575|
|rgt 4x               |    0.20|  5.0238|   17.70 GB|13,365,543|
|drct 4x              |    0.18|  5.7059|    7.09 GB|14,139,579|
|drct_l 4x            |    0.09| 11.3808|    7.21 GB|27,580,719|
|drct_xl 4x           |    0.07| 13.3878|    7.25 GB|32,061,099|

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 3x |  723.41|  0.0014|    0.14 GB|    48,411|
|ultracompact 3x      |  149.57|  0.0067|    0.22 GB|   313,371|
|spanplus_sts 3x      |  137.74|  0.0073|    0.44 GB|   687,091|
|compact 3x           |   80.33|  0.0124|    0.22 GB|   609,307|
|spanplus_s 3x        |   67.93|  0.0147|    0.64 GB|   684,067|
|spanplus_st 3x       |   61.06|  0.0164|    0.63 GB| 2,227,635|
|span 3x              |   60.11|  0.0166|    1.19 GB| 2,227,635|
|spanplus 3x          |   44.43|  0.0225|    0.83 GB| 2,223,075|
|realcugan 3x         |   16.13|  0.0620|    3.43 GB| 1,286,326|
|esrgan_lite 3x       |    6.20|  0.1612|    0.79 GB| 5,011,907|
|omnisr 3x            |    4.81|  0.2078|    1.40 GB|   793,259|
|plksr 3x             |    2.62|  0.3813|    0.46 GB| 5,538,971|
|realplksr 3x         |    2.20|  0.4555|    0.47 GB| 7,377,563|
|esrgan 3x            |    1.89|  0.5279|    1.46 GB|16,661,059|
|swinir_s 3x          |    1.07|  0.9353|    1.73 GB|   918,267|
|srformer_light 3x    |    1.06|  0.9455|    1.56 GB|   861,387|
|atd_light 3x         |    1.03|  0.9671|    3.67 GB|   759,699|
|swinir_m 3x          |    0.68|  1.4747|    3.12 GB|11,937,127|
|hat_s 3x             |    0.49|  2.0562|   10.87 GB| 9,658,111|
|hat_m 3x             |    0.43|  2.3190|   11.55 GB|20,809,435|
|srformer 3x          |    0.27|  3.6562|    3.90 GB|10,580,431|
|dat_2 3x             |    0.26|  3.7858|    4.93 GB|11,249,059|
|atd 3x               |    0.26|  3.7946|    7.98 GB|20,297,857|
|rgt_s 3x             |    0.26|  3.8180|   17.61 GB|10,235,695|
|hat_l 3x             |    0.22|  4.4750|   11.63 GB|40,883,503|
|rgt 3x               |    0.20|  5.0251|   17.65 GB|13,402,471|
|drct 3x              |    0.18|  5.6893|    7.05 GB|14,176,507|
|drct_l 3x            |    0.09| 11.3328|    7.16 GB|27,617,647|
|drct_xl 3x           |    0.07| 13.5032|    7.20 GB|32,098,027|
|swinir_l 3x          |-       |-       |-       |-         |

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 2x |  778.53|  0.0013|    0.09 GB|    45,156|
|ultracompact 2x      |  153.68|  0.0065|    0.19 GB|   304,716|
|spanplus_sts 2x      |  145.48|  0.0069|    0.41 GB|   682,756|
|spanplus_s 2x        |   82.54|  0.0121|    0.41 GB|   681,467|
|compact 2x           |   81.56|  0.0123|    0.19 GB|   600,652|
|spanplus_st 2x       |   61.54|  0.0162|    0.60 GB| 2,221,140|
|span 2x              |   60.64|  0.0165|    1.15 GB| 2,221,140|
|spanplus 2x          |   51.30|  0.0195|    0.60 GB| 2,219,195|
|realcugan 2x         |   34.35|  0.0291|    1.54 GB| 1,284,598|
|esrgan_lite 2x       |    6.45|  0.1551|    0.76 GB| 5,011,907|
|omnisr 2x            |    4.84|  0.2066|    1.37 GB|   784,604|
|plksr 2x             |    2.63|  0.3803|    0.43 GB| 5,530,316|
|realplksr 2x         |    2.22|  0.4514|    0.43 GB| 7,368,908|
|esrgan 2x            |    1.94|  0.5154|    0.98 GB|16,661,059|
|swinir_s 2x          |    1.07|  0.9320|    1.69 GB|   910,152|
|srformer_light 2x    |    1.06|  0.9452|    1.53 GB|   853,272|
|atd_light 2x         |    1.04|  0.9582|    3.63 GB|   753,204|
|swinir_m 2x          |    0.69|  1.4481|    3.11 GB|11,752,487|
|hat_s 2x             |    0.49|  2.0582|   10.84 GB| 9,473,471|
|hat_m 2x             |    0.43|  2.3171|   11.52 GB|20,624,795|
|swinir_l 2x          |    0.38|  2.6250|    4.17 GB|27,976,131|
|srformer 2x          |    0.28|  3.6237|    3.86 GB|10,395,791|
|dat_2 2x             |    0.27|  3.7541|    4.90 GB|11,064,419|
|rgt_s 2x             |    0.27|  3.7546|   17.58 GB|10,051,055|
|atd 2x               |    0.27|  3.7638|    7.93 GB|20,113,217|
|hat_l 2x             |    0.22|  4.4662|   11.59 GB|40,698,863|
|rgt 2x               |    0.20|  4.9306|   17.62 GB|13,217,831|
|drct 2x              |    0.18|  5.6753|    7.01 GB|13,991,867|
|drct_l 2x            |    0.09| 11.3548|    7.13 GB|27,433,007|
|drct_xl 2x           |    0.07| 13.3931|    7.16 GB|31,913,387|

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 1x |  758.10|  0.0013|    0.07 GB|    43,203|
|ultracompact 1x      |  154.66|  0.0065|    0.17 GB|   299,523|
|spanplus_sts 1x      |  140.61|  0.0071|    0.39 GB|   680,155|
|spanplus_s 1x        |   97.06|  0.0103|    0.39 GB|   679,907|
|compact 1x           |   81.85|  0.0122|    0.17 GB|   595,459|
|spanplus_st 1x       |   61.61|  0.0162|    0.58 GB| 2,217,243|
|span 1x              |   60.77|  0.0165|    1.13 GB| 2,217,243|
|spanplus 1x          |   54.85|  0.0182|    0.58 GB| 2,216,867|
|esrgan_lite 1x       |    6.61|  0.1513|    0.74 GB| 5,002,659|
|omnisr 1x            |    4.83|  0.2070|    1.35 GB|   779,411|
|plksr 1x             |    2.63|  0.3803|    0.41 GB| 5,525,123|
|realplksr 1x         |    2.21|  0.4534|    0.41 GB| 7,363,715|
|esrgan 1x            |    1.96|  0.5091|    0.97 GB|16,624,131|
|atd_light 1x         |    1.08|  0.9267|    3.61 GB|   749,307|
|swinir_s 1x          |    1.08|  0.9282|    1.67 GB|   905,283|
|srformer_light 1x    |    1.06|  0.9453|    1.51 GB|   848,403|
|swinir_m 1x          |    0.69|  1.4472|    3.10 GB|11,604,775|
|hat_s 1x             |    0.49|  2.0376|   10.82 GB| 9,325,759|
|hat_m 1x             |    0.44|  2.2986|   11.50 GB|20,477,083|
|swinir_l 1x          |    0.38|  2.6269|    4.16 GB|27,976,131|
|srformer 1x          |    0.28|  3.5928|    3.84 GB|10,248,079|
|atd 1x               |    0.27|  3.7589|    7.91 GB|19,965,505|
|dat_2 1x             |    0.27|  3.7594|    4.88 GB|10,916,707|
|rgt_s 1x             |    0.26|  3.7915|   17.56 GB| 9,903,343|
|hat_l 1x             |    0.23|  4.4400|   11.57 GB|40,551,151|
|rgt 1x               |    0.20|  4.9955|   17.60 GB|13,070,119|
|drct 1x              |    0.18|  5.6670|    6.99 GB|13,844,155|
|drct_l 1x            |    0.09| 11.3224|    7.10 GB|27,285,295|
|drct_xl 1x           |    0.08| 13.1632|    7.14 GB|31,765,675|
|realcugan 1x         |-       |-       |-       |-         |

## By Architecture

### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd 4x               |    0.26|  3.7942|    7.94 GB|20,260,929|
|atd 3x               |    0.26|  3.7946|    7.98 GB|20,297,857|
|atd 2x               |    0.27|  3.7638|    7.93 GB|20,113,217|
|atd 1x               |    0.27|  3.7589|    7.91 GB|19,965,505|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd_light 4x         |    1.06|  0.9401|    3.72 GB|   768,792|
|atd_light 3x         |    1.03|  0.9671|    3.67 GB|   759,699|
|atd_light 2x         |    1.04|  0.9582|    3.63 GB|   753,204|
|atd_light 1x         |    1.08|  0.9267|    3.61 GB|   749,307|

### compact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|compact 4x           |   77.36|  0.0129|    0.27 GB|   621,424|
|compact 3x           |   80.33|  0.0124|    0.22 GB|   609,307|
|compact 2x           |   81.56|  0.0123|    0.19 GB|   600,652|
|compact 1x           |   81.85|  0.0122|    0.17 GB|   595,459|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|dat_2 4x             |    0.27|  3.7707|    4.98 GB|11,212,131|
|dat_2 3x             |    0.26|  3.7858|    4.93 GB|11,249,059|
|dat_2 2x             |    0.27|  3.7541|    4.90 GB|11,064,419|
|dat_2 1x             |    0.27|  3.7594|    4.88 GB|10,916,707|

### drct
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct 4x              |    0.18|  5.7059|    7.09 GB|14,139,579|
|drct 3x              |    0.18|  5.6893|    7.05 GB|14,176,507|
|drct 2x              |    0.18|  5.6753|    7.01 GB|13,991,867|
|drct 1x              |    0.18|  5.6670|    6.99 GB|13,844,155|

### drct_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_l 4x            |    0.09| 11.3808|    7.21 GB|27,580,719|
|drct_l 3x            |    0.09| 11.3328|    7.16 GB|27,617,647|
|drct_l 2x            |    0.09| 11.3548|    7.13 GB|27,433,007|
|drct_l 1x            |    0.09| 11.3224|    7.10 GB|27,285,295|

### drct_xl
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_xl 4x           |    0.07| 13.3878|    7.25 GB|32,061,099|
|drct_xl 3x           |    0.07| 13.5032|    7.20 GB|32,098,027|
|drct_xl 2x           |    0.07| 13.3931|    7.16 GB|31,913,387|
|drct_xl 1x           |    0.08| 13.1632|    7.14 GB|31,765,675|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan 4x            |    1.84|  0.5438|    2.53 GB|16,697,987|
|esrgan 3x            |    1.89|  0.5279|    1.46 GB|16,661,059|
|esrgan 2x            |    1.94|  0.5154|    0.98 GB|16,661,059|
|esrgan 1x            |    1.96|  0.5091|    0.97 GB|16,624,131|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan_lite 4x       |    5.91|  0.1693|    1.31 GB| 5,021,155|
|esrgan_lite 3x       |    6.20|  0.1612|    0.79 GB| 5,011,907|
|esrgan_lite 2x       |    6.45|  0.1551|    0.76 GB| 5,011,907|
|esrgan_lite 1x       |    6.61|  0.1513|    0.74 GB| 5,002,659|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_l 4x             |    0.22|  4.5012|   11.68 GB|40,846,575|
|hat_l 3x             |    0.22|  4.4750|   11.63 GB|40,883,503|
|hat_l 2x             |    0.22|  4.4662|   11.59 GB|40,698,863|
|hat_l 1x             |    0.23|  4.4400|   11.57 GB|40,551,151|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_m 4x             |    0.43|  2.3511|   11.60 GB|20,772,507|
|hat_m 3x             |    0.43|  2.3190|   11.55 GB|20,809,435|
|hat_m 2x             |    0.43|  2.3171|   11.52 GB|20,624,795|
|hat_m 1x             |    0.44|  2.2986|   11.50 GB|20,477,083|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_s 4x             |    0.48|  2.0885|   10.92 GB| 9,621,183|
|hat_s 3x             |    0.49|  2.0562|   10.87 GB| 9,658,111|
|hat_s 2x             |    0.49|  2.0582|   10.84 GB| 9,473,471|
|hat_s 1x             |    0.49|  2.0376|   10.82 GB| 9,325,759|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|omnisr 4x            |    4.81|  0.2081|    1.45 GB|   805,376|
|omnisr 3x            |    4.81|  0.2078|    1.40 GB|   793,259|
|omnisr 2x            |    4.84|  0.2066|    1.37 GB|   784,604|
|omnisr 1x            |    4.83|  0.2070|    1.35 GB|   779,411|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|plksr 4x             |    2.62|  0.3816|    0.51 GB| 5,551,088|
|plksr 3x             |    2.62|  0.3813|    0.46 GB| 5,538,971|
|plksr 2x             |    2.63|  0.3803|    0.43 GB| 5,530,316|
|plksr 1x             |    2.63|  0.3803|    0.41 GB| 5,525,123|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realcugan 4x         |   26.42|  0.0379|    1.93 GB| 1,406,812|
|realcugan 3x         |   16.13|  0.0620|    3.43 GB| 1,286,326|
|realcugan 2x         |   34.35|  0.0291|    1.54 GB| 1,284,598|
|realcugan 1x         |-       |-       |-       |-         |

### realplksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr 4x         |    2.20|  0.4549|    0.52 GB| 7,389,680|
|realplksr 3x         |    2.20|  0.4555|    0.47 GB| 7,377,563|
|realplksr 2x         |    2.22|  0.4514|    0.43 GB| 7,368,908|
|realplksr 1x         |    2.21|  0.4534|    0.41 GB| 7,363,715|

### rgt
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt 4x               |    0.20|  5.0238|   17.70 GB|13,365,543|
|rgt 3x               |    0.20|  5.0251|   17.65 GB|13,402,471|
|rgt 2x               |    0.20|  4.9306|   17.62 GB|13,217,831|
|rgt 1x               |    0.20|  4.9955|   17.60 GB|13,070,119|

### rgt_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt_s 4x             |    0.26|  3.8104|   17.66 GB|10,198,767|
|rgt_s 3x             |    0.26|  3.8180|   17.61 GB|10,235,695|
|rgt_s 2x             |    0.27|  3.7546|   17.58 GB|10,051,055|
|rgt_s 1x             |    0.26|  3.7915|   17.56 GB| 9,903,343|

### span
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|span 4x              |   59.66|  0.0168|    1.23 GB| 2,236,728|
|span 3x              |   60.11|  0.0166|    1.19 GB| 2,227,635|
|span 2x              |   60.64|  0.0165|    1.15 GB| 2,221,140|
|span 1x              |   60.77|  0.0165|    1.13 GB| 2,217,243|

### spanplus
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus 4x          |   38.28|  0.0261|    1.41 GB| 2,228,507|
|spanplus 3x          |   44.43|  0.0225|    0.83 GB| 2,223,075|
|spanplus 2x          |   51.30|  0.0195|    0.60 GB| 2,219,195|
|spanplus 1x          |   54.85|  0.0182|    0.58 GB| 2,216,867|

### spanplus_s
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_s 4x        |   54.13|  0.0185|    1.09 GB|   687,707|
|spanplus_s 3x        |   67.93|  0.0147|    0.64 GB|   684,067|
|spanplus_s 2x        |   82.54|  0.0121|    0.41 GB|   681,467|
|spanplus_s 1x        |   97.06|  0.0103|    0.39 GB|   679,907|

### spanplus_st
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_st 4x       |   59.86|  0.0167|    0.68 GB| 2,236,728|
|spanplus_st 3x       |   61.06|  0.0164|    0.63 GB| 2,227,635|
|spanplus_st 2x       |   61.54|  0.0162|    0.60 GB| 2,221,140|
|spanplus_st 1x       |   61.61|  0.0162|    0.58 GB| 2,217,243|

### spanplus_sts
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|spanplus_sts 4x      |  135.79|  0.0074|    0.49 GB|   693,160|
|spanplus_sts 3x      |  137.74|  0.0073|    0.44 GB|   687,091|
|spanplus_sts 2x      |  145.48|  0.0069|    0.41 GB|   682,756|
|spanplus_sts 1x      |  140.61|  0.0071|    0.39 GB|   680,155|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer 4x          |    0.27|  3.6675|    3.95 GB|10,543,503|
|srformer 3x          |    0.27|  3.6562|    3.90 GB|10,580,431|
|srformer 2x          |    0.28|  3.6237|    3.86 GB|10,395,791|
|srformer 1x          |    0.28|  3.5928|    3.84 GB|10,248,079|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer_light 4x    |    1.05|  0.9486|    1.61 GB|   872,748|
|srformer_light 3x    |    1.06|  0.9455|    1.56 GB|   861,387|
|srformer_light 2x    |    1.06|  0.9452|    1.53 GB|   853,272|
|srformer_light 1x    |    1.06|  0.9453|    1.51 GB|   848,403|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  551.50|  0.0018|    0.23 GB|    52,968|
|superultracompact 3x |  723.41|  0.0014|    0.14 GB|    48,411|
|superultracompact 2x |  778.53|  0.0013|    0.09 GB|    45,156|
|superultracompact 1x |  758.10|  0.0013|    0.07 GB|    43,203|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_l 4x          |    0.37|  2.6711|    4.25 GB|28,013,059|
|swinir_l 3x          |-       |-       |-       |-         |
|swinir_l 2x          |    0.38|  2.6250|    4.17 GB|27,976,131|
|swinir_l 1x          |    0.38|  2.6269|    4.16 GB|27,976,131|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_m 4x          |    0.68|  1.4674|    3.19 GB|11,900,199|
|swinir_m 3x          |    0.68|  1.4747|    3.12 GB|11,937,127|
|swinir_m 2x          |    0.69|  1.4481|    3.11 GB|11,752,487|
|swinir_m 1x          |    0.69|  1.4472|    3.10 GB|11,604,775|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_s 4x          |    1.07|  0.9364|    1.78 GB|   929,628|
|swinir_s 3x          |    1.07|  0.9353|    1.73 GB|   918,267|
|swinir_s 2x          |    1.07|  0.9320|    1.69 GB|   910,152|
|swinir_s 1x          |    1.08|  0.9282|    1.67 GB|   905,283|

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|ultracompact 4x      |  139.99|  0.0071|    0.27 GB|   325,488|
|ultracompact 3x      |  149.57|  0.0067|    0.22 GB|   313,371|
|ultracompact 2x      |  153.68|  0.0065|    0.19 GB|   304,716|
|ultracompact 1x      |  154.66|  0.0065|    0.17 GB|   299,523|