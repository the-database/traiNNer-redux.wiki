All benchmarks were generated using [benchmark_archs.py](https://github.com/the-database/traiNNer-redux/blob/master/scripts/benchmarking/benchmark_archs.py). The benchmarks were done on a Windows 11 PC with RTX 4090 + i9-13000K. 

Note that these benchmarks only measure the raw inference step of these architectures. In practice, several other factors may contribute to results not matching the benchmarks shown here. For example, when comparing two architectures with the same inference speed but one has double the VRAM usage, the one with less VRAM usage be faster to upscale with for larger images, because the one with higher VRAM usage would require tiling to avoid running out of VRAM in order to upscale a large image while the one with lower VRAM usage could upscale the entire image at once without tiling.

## By Scale
### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  555.31|  0.0018|    0.23 GB|    52,968|
|ultracompact 4x      |  141.38|  0.0071|    0.27 GB|   325,488|
|compact 4x           |   78.42|  0.0128|    0.27 GB|   621,424|
|span 4x              |   59.64|  0.0168|    1.23 GB| 2,236,728|
|realcugan 4x         |   26.80|  0.0373|    1.93 GB| 1,406,812|
|esrgan_lite 4x       |    5.94|  0.1684|    1.31 GB| 5,021,155|
|omnisr 4x            |    4.88|  0.2050|    1.45 GB|   805,376|
|plksr 4x             |    2.66|  0.3764|    0.51 GB| 5,551,088|
|realplksr 4x         |    2.23|  0.4481|    0.52 GB| 7,389,680|
|esrgan 4x            |    1.84|  0.5420|    2.53 GB|16,697,987|
|swinir_s 4x          |    1.08|  0.9266|    1.78 GB|   929,628|
|atd_light 4x         |    1.07|  0.9366|    3.72 GB|   768,792|
|srformer_light 4x    |    1.06|  0.9433|    1.61 GB|   872,748|
|swinir_m 4x          |    0.69|  1.4543|    3.19 GB|11,900,199|
|hat_s 4x             |    0.48|  2.0623|   10.92 GB| 9,621,183|
|hat_m 4x             |    0.42|  2.3592|   11.60 GB|20,772,507|
|swinir_l 4x          |    0.39|  2.5946|    4.25 GB|28,013,059|
|srformer 4x          |    0.28|  3.6279|    3.95 GB|10,543,503|
|atd 4x               |    0.27|  3.7457|    7.94 GB|20,260,929|
|dat_2 4x             |    0.27|  3.7543|    4.98 GB|11,212,131|
|rgt_s 4x             |    0.26|  3.8865|   17.66 GB|10,198,767|
|hat_l 4x             |    0.23|  4.4354|   11.68 GB|40,846,575|
|rgt 4x               |    0.20|  5.1071|   17.70 GB|13,365,543|
|drct 4x              |    0.17|  5.8182|    7.09 GB|14,139,579|
|drct_l 4x            |    0.09| 11.4840|    7.21 GB|27,580,719|
|drct_xl 4x           |    0.07| 13.4234|    7.25 GB|32,061,099|

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 3x |  731.21|  0.0014|    0.14 GB|    48,411|
|ultracompact 3x      |  151.89|  0.0066|    0.22 GB|   313,371|
|compact 3x           |   81.35|  0.0123|    0.22 GB|   609,307|
|span 3x              |   60.90|  0.0164|    1.19 GB| 2,227,635|
|realcugan 3x         |   16.36|  0.0611|    3.43 GB| 1,286,326|
|esrgan_lite 3x       |    6.16|  0.1622|    0.79 GB| 5,011,907|
|omnisr 3x            |    4.89|  0.2046|    1.40 GB|   793,259|
|plksr 3x             |    2.65|  0.3773|    0.46 GB| 5,538,971|
|realplksr 3x         |    2.22|  0.4511|    0.47 GB| 7,377,563|
|esrgan 3x            |    1.89|  0.5286|    1.46 GB|16,661,059|
|swinir_s 3x          |    1.08|  0.9243|    1.73 GB|   918,267|
|atd_light 3x         |    1.07|  0.9324|    3.67 GB|   759,699|
|srformer_light 3x    |    1.07|  0.9372|    1.56 GB|   861,387|
|swinir_m 3x          |    0.70|  1.4364|    3.12 GB|11,937,127|
|hat_s 3x             |    0.49|  2.0334|   10.87 GB| 9,658,111|
|hat_m 3x             |    0.44|  2.2886|   11.55 GB|20,809,435|
|srformer 3x          |    0.28|  3.6189|    3.90 GB|10,580,431|
|dat_2 3x             |    0.27|  3.7283|    4.93 GB|11,249,059|
|atd 3x               |    0.27|  3.7371|    7.98 GB|20,297,857|
|rgt_s 3x             |    0.25|  3.9303|   17.61 GB|10,235,695|
|hat_l 3x             |    0.23|  4.4062|   11.63 GB|40,883,503|
|rgt 3x               |    0.20|  5.0437|   17.65 GB|13,402,471|
|drct 3x              |    0.17|  5.7698|    7.05 GB|14,176,507|
|drct_l 3x            |    0.09| 11.4124|    7.16 GB|27,617,647|
|drct_xl 3x           |    0.07| 13.5126|    7.20 GB|32,098,027|
|swinir_l 3x          |-       |-       |-       |-         |

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 2x |  785.98|  0.0013|    0.09 GB|    45,156|
|ultracompact 2x      |  155.87|  0.0064|    0.19 GB|   304,716|
|compact 2x           |   83.06|  0.0120|    0.19 GB|   600,652|
|span 2x              |   60.69|  0.0165|    1.15 GB| 2,221,140|
|realcugan 2x         |   34.85|  0.0287|    1.54 GB| 1,284,598|
|esrgan_lite 2x       |    6.40|  0.1563|    0.76 GB| 5,011,907|
|omnisr 2x            |    4.92|  0.2032|    1.37 GB|   784,604|
|plksr 2x             |    2.67|  0.3752|    0.43 GB| 5,530,316|
|realplksr 2x         |    2.21|  0.4533|    0.43 GB| 7,368,908|
|esrgan 2x            |    1.89|  0.5278|    0.98 GB|16,661,059|
|swinir_s 2x          |    1.08|  0.9242|    1.69 GB|   910,152|
|atd_light 2x         |    1.06|  0.9466|    3.63 GB|   753,204|
|srformer_light 2x    |    1.06|  0.9470|    1.53 GB|   853,272|
|swinir_m 2x          |    0.70|  1.4339|    3.11 GB|11,752,487|
|hat_s 2x             |    0.49|  2.0329|   10.84 GB| 9,473,471|
|hat_m 2x             |    0.44|  2.2777|   11.52 GB|20,624,795|
|swinir_l 2x          |    0.39|  2.5421|    4.17 GB|27,976,131|
|srformer 2x          |    0.28|  3.5961|    3.86 GB|10,395,791|
|dat_2 2x             |    0.27|  3.7167|    4.90 GB|11,064,419|
|atd 2x               |    0.27|  3.7302|    7.93 GB|20,113,217|
|rgt_s 2x             |    0.25|  3.9775|   17.58 GB|10,051,055|
|hat_l 2x             |    0.23|  4.3908|   11.59 GB|40,698,863|
|rgt 2x               |    0.19|  5.2404|   17.62 GB|13,217,831|
|drct 2x              |    0.17|  5.7301|    7.01 GB|13,991,867|
|drct_l 2x            |    0.09| 11.4895|    7.13 GB|27,433,007|
|drct_xl 2x           |    0.08| 13.2553|    7.16 GB|31,913,387|

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 1x |  756.92|  0.0013|    0.07 GB|    43,203|
|ultracompact 1x      |  157.35|  0.0064|    0.17 GB|   299,523|
|compact 1x           |   83.48|  0.0120|    0.17 GB|   595,459|
|span 1x              |   60.83|  0.0164|    1.13 GB| 2,217,243|
|esrgan_lite 1x       |    6.36|  0.1573|    0.74 GB| 5,002,659|
|omnisr 1x            |    4.93|  0.2029|    1.35 GB|   779,411|
|plksr 1x             |    2.67|  0.3750|    0.41 GB| 5,525,123|
|realplksr 1x         |    2.21|  0.4527|    0.41 GB| 7,363,715|
|esrgan 1x            |    1.85|  0.5406|    0.97 GB|16,624,131|
|swinir_s 1x          |    1.07|  0.9325|    1.67 GB|   905,283|
|atd_light 1x         |    1.05|  0.9484|    3.61 GB|   749,307|
|srformer_light 1x    |    1.05|  0.9493|    1.51 GB|   848,403|
|swinir_m 1x          |    0.69|  1.4406|    3.10 GB|11,604,775|
|hat_s 1x             |    0.50|  2.0102|   10.82 GB| 9,325,759|
|hat_m 1x             |    0.44|  2.2572|   11.50 GB|20,477,083|
|swinir_l 1x          |    0.39|  2.5432|    4.16 GB|27,976,131|
|srformer 1x          |    0.28|  3.5960|    3.84 GB|10,248,079|
|atd 1x               |    0.27|  3.6978|    7.91 GB|19,965,505|
|dat_2 1x             |    0.26|  3.7876|    4.88 GB|10,916,707|
|rgt_s 1x             |    0.25|  4.0548|   17.56 GB| 9,903,343|
|hat_l 1x             |    0.23|  4.3670|   11.57 GB|40,551,151|
|rgt 1x               |    0.20|  4.9740|   17.60 GB|13,070,119|
|drct 1x              |    0.18|  5.6145|    6.99 GB|13,844,155|
|drct_l 1x            |    0.09| 11.2663|    7.10 GB|27,285,295|
|drct_xl 1x           |    0.08| 13.1221|    7.14 GB|31,765,675|
|realcugan 1x         |-       |-       |-       |-         |

## By Architecture
### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd 4x               |    0.27|  3.7457|    7.94 GB|20,260,929|
|atd 3x               |    0.27|  3.7371|    7.98 GB|20,297,857|
|atd 2x               |    0.27|  3.7302|    7.93 GB|20,113,217|
|atd 1x               |    0.27|  3.6978|    7.91 GB|19,965,505|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd_light 4x         |    1.07|  0.9366|    3.72 GB|   768,792|
|atd_light 3x         |    1.07|  0.9324|    3.67 GB|   759,699|
|atd_light 2x         |    1.06|  0.9466|    3.63 GB|   753,204|
|atd_light 1x         |    1.05|  0.9484|    3.61 GB|   749,307|

### compact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|compact 4x           |   78.42|  0.0128|    0.27 GB|   621,424|
|compact 3x           |   81.35|  0.0123|    0.22 GB|   609,307|
|compact 2x           |   83.06|  0.0120|    0.19 GB|   600,652|
|compact 1x           |   83.48|  0.0120|    0.17 GB|   595,459|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|dat_2 4x             |    0.27|  3.7543|    4.98 GB|11,212,131|
|dat_2 3x             |    0.27|  3.7283|    4.93 GB|11,249,059|
|dat_2 2x             |    0.27|  3.7167|    4.90 GB|11,064,419|
|dat_2 1x             |    0.26|  3.7876|    4.88 GB|10,916,707|

### drct
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct 4x              |    0.17|  5.8182|    7.09 GB|14,139,579|
|drct 3x              |    0.17|  5.7698|    7.05 GB|14,176,507|
|drct 2x              |    0.17|  5.7301|    7.01 GB|13,991,867|
|drct 1x              |    0.18|  5.6145|    6.99 GB|13,844,155|

### drct_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_l 4x            |    0.09| 11.4840|    7.21 GB|27,580,719|
|drct_l 3x            |    0.09| 11.4124|    7.16 GB|27,617,647|
|drct_l 2x            |    0.09| 11.4895|    7.13 GB|27,433,007|
|drct_l 1x            |    0.09| 11.2663|    7.10 GB|27,285,295|

### drct_xl
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|drct_xl 4x           |    0.07| 13.4234|    7.25 GB|32,061,099|
|drct_xl 3x           |    0.07| 13.5126|    7.20 GB|32,098,027|
|drct_xl 2x           |    0.08| 13.2553|    7.16 GB|31,913,387|
|drct_xl 1x           |    0.08| 13.1221|    7.14 GB|31,765,675|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan 4x            |    1.84|  0.5420|    2.53 GB|16,697,987|
|esrgan 3x            |    1.89|  0.5286|    1.46 GB|16,661,059|
|esrgan 2x            |    1.89|  0.5278|    0.98 GB|16,661,059|
|esrgan 1x            |    1.85|  0.5406|    0.97 GB|16,624,131|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan_lite 4x       |    5.94|  0.1684|    1.31 GB| 5,021,155|
|esrgan_lite 3x       |    6.16|  0.1622|    0.79 GB| 5,011,907|
|esrgan_lite 2x       |    6.40|  0.1563|    0.76 GB| 5,011,907|
|esrgan_lite 1x       |    6.36|  0.1573|    0.74 GB| 5,002,659|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_l 4x             |    0.23|  4.4354|   11.68 GB|40,846,575|
|hat_l 3x             |    0.23|  4.4062|   11.63 GB|40,883,503|
|hat_l 2x             |    0.23|  4.3908|   11.59 GB|40,698,863|
|hat_l 1x             |    0.23|  4.3670|   11.57 GB|40,551,151|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_m 4x             |    0.42|  2.3592|   11.60 GB|20,772,507|
|hat_m 3x             |    0.44|  2.2886|   11.55 GB|20,809,435|
|hat_m 2x             |    0.44|  2.2777|   11.52 GB|20,624,795|
|hat_m 1x             |    0.44|  2.2572|   11.50 GB|20,477,083|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_s 4x             |    0.48|  2.0623|   10.92 GB| 9,621,183|
|hat_s 3x             |    0.49|  2.0334|   10.87 GB| 9,658,111|
|hat_s 2x             |    0.49|  2.0329|   10.84 GB| 9,473,471|
|hat_s 1x             |    0.50|  2.0102|   10.82 GB| 9,325,759|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|omnisr 4x            |    4.88|  0.2050|    1.45 GB|   805,376|
|omnisr 3x            |    4.89|  0.2046|    1.40 GB|   793,259|
|omnisr 2x            |    4.92|  0.2032|    1.37 GB|   784,604|
|omnisr 1x            |    4.93|  0.2029|    1.35 GB|   779,411|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|plksr 4x             |    2.66|  0.3764|    0.51 GB| 5,551,088|
|plksr 3x             |    2.65|  0.3773|    0.46 GB| 5,538,971|
|plksr 2x             |    2.67|  0.3752|    0.43 GB| 5,530,316|
|plksr 1x             |    2.67|  0.3750|    0.41 GB| 5,525,123|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realcugan 4x         |   26.80|  0.0373|    1.93 GB| 1,406,812|
|realcugan 3x         |   16.36|  0.0611|    3.43 GB| 1,286,326|
|realcugan 2x         |   34.85|  0.0287|    1.54 GB| 1,284,598|
|realcugan 1x         |-       |-       |-       |-         |

### realplksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr 4x         |    2.23|  0.4481|    0.52 GB| 7,389,680|
|realplksr 3x         |    2.22|  0.4511|    0.47 GB| 7,377,563|
|realplksr 2x         |    2.21|  0.4533|    0.43 GB| 7,368,908|
|realplksr 1x         |    2.21|  0.4527|    0.41 GB| 7,363,715|

### rgt
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt 4x               |    0.20|  5.1071|   17.70 GB|13,365,543|
|rgt 3x               |    0.20|  5.0437|   17.65 GB|13,402,471|
|rgt 2x               |    0.19|  5.2404|   17.62 GB|13,217,831|
|rgt 1x               |    0.20|  4.9740|   17.60 GB|13,070,119|

### rgt_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|rgt_s 4x             |    0.26|  3.8865|   17.66 GB|10,198,767|
|rgt_s 3x             |    0.25|  3.9303|   17.61 GB|10,235,695|
|rgt_s 2x             |    0.25|  3.9775|   17.58 GB|10,051,055|
|rgt_s 1x             |    0.25|  4.0548|   17.56 GB| 9,903,343|

### span
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|span 4x              |   59.64|  0.0168|    1.23 GB| 2,236,728|
|span 3x              |   60.90|  0.0164|    1.19 GB| 2,227,635|
|span 2x              |   60.69|  0.0165|    1.15 GB| 2,221,140|
|span 1x              |   60.83|  0.0164|    1.13 GB| 2,217,243|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer 4x          |    0.28|  3.6279|    3.95 GB|10,543,503|
|srformer 3x          |    0.28|  3.6189|    3.90 GB|10,580,431|
|srformer 2x          |    0.28|  3.5961|    3.86 GB|10,395,791|
|srformer 1x          |    0.28|  3.5960|    3.84 GB|10,248,079|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer_light 4x    |    1.06|  0.9433|    1.61 GB|   872,748|
|srformer_light 3x    |    1.07|  0.9372|    1.56 GB|   861,387|
|srformer_light 2x    |    1.06|  0.9470|    1.53 GB|   853,272|
|srformer_light 1x    |    1.05|  0.9493|    1.51 GB|   848,403|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  555.31|  0.0018|    0.23 GB|    52,968|
|superultracompact 3x |  731.21|  0.0014|    0.14 GB|    48,411|
|superultracompact 2x |  785.98|  0.0013|    0.09 GB|    45,156|
|superultracompact 1x |  756.92|  0.0013|    0.07 GB|    43,203|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_l 4x          |    0.39|  2.5946|    4.25 GB|28,013,059|
|swinir_l 3x          |-       |-       |-       |-         |
|swinir_l 2x          |    0.39|  2.5421|    4.17 GB|27,976,131|
|swinir_l 1x          |    0.39|  2.5432|    4.16 GB|27,976,131|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_m 4x          |    0.69|  1.4543|    3.19 GB|11,900,199|
|swinir_m 3x          |    0.70|  1.4364|    3.12 GB|11,937,127|
|swinir_m 2x          |    0.70|  1.4339|    3.11 GB|11,752,487|
|swinir_m 1x          |    0.69|  1.4406|    3.10 GB|11,604,775|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_s 4x          |    1.08|  0.9266|    1.78 GB|   929,628|
|swinir_s 3x          |    1.08|  0.9243|    1.73 GB|   918,267|
|swinir_s 2x          |    1.08|  0.9242|    1.69 GB|   910,152|
|swinir_s 1x          |    1.07|  0.9325|    1.67 GB|   905,283|

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|ultracompact 4x      |  141.38|  0.0071|    0.27 GB|   325,488|
|ultracompact 3x      |  151.89|  0.0066|    0.22 GB|   313,371|
|ultracompact 2x      |  155.87|  0.0064|    0.19 GB|   304,716|
|ultracompact 1x      |  157.35|  0.0064|    0.17 GB|   299,523|