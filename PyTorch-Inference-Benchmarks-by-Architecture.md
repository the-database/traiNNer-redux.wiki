# RTX 4090 + i9-13900K
## By Scale
### 4x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  556.04|  0.0018|    0.23 GB|    52,968|
|ultracompact 4x      |  141.35|  0.0071|    0.27 GB|   325,488|
|compact 4x           |   78.48|  0.0127|    0.27 GB|   621,424|
|span 4x              |   60.53|  0.0165|    1.23 GB| 2,236,728|
|realcugan 4x         |   26.81|  0.0373|    1.93 GB| 1,406,812|
|esrgan_lite 4x       |    6.01|  0.1665|    1.31 GB| 5,021,155|
|omnisr 4x            |    4.87|  0.2052|    1.45 GB|   805,376|
|plksr 4x             |    2.64|  0.3786|    0.51 GB| 5,551,088|
|realplksr 4x         |    2.21|  0.4520|    0.52 GB| 7,389,680|
|esrgan 4x            |    1.86|  0.5365|    2.53 GB|16,697,987|
|swinir_s 4x          |    1.11|  0.9006|    1.78 GB|   929,628|
|srformer_light 4x    |    1.09|  0.9134|    1.61 GB|   872,748|
|atd_light 4x         |    1.09|  0.9181|    3.72 GB|   768,792|
|swinir_m 4x          |    0.71|  1.4173|    3.19 GB|11,900,199|
|hat_s 4x             |    0.44|  2.2884|   11.60 GB|20,772,507|
|swinir_l 4x          |    0.39|  2.5767|    4.25 GB|28,013,059|
|srformer 4x          |    0.28|  3.5195|    3.95 GB|10,543,503|
|dat_2 4x             |    0.27|  3.7208|    4.98 GB|11,212,131|
|atd 4x               |    0.27|  3.7423|    7.94 GB|20,260,929|
|hat_l 4x             |    0.23|  4.4138|   11.68 GB|40,846,575|
|hat_m 4x             |    0.23|  4.4179|   11.67 GB|40,846,575|

### 3x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 3x |  729.16|  0.0014|    0.14 GB|    48,411|
|ultracompact 3x      |  152.16|  0.0066|    0.22 GB|   313,371|
|compact 3x           |   81.40|  0.0123|    0.22 GB|   609,307|
|span 3x              |   61.22|  0.0163|    1.19 GB| 2,227,635|
|realcugan 3x         |   16.34|  0.0612|    3.43 GB| 1,286,326|
|esrgan_lite 3x       |    6.32|  0.1582|    0.79 GB| 5,011,907|
|omnisr 3x            |    4.88|  0.2047|    1.40 GB|   793,259|
|plksr 3x             |    2.65|  0.3775|    0.46 GB| 5,538,971|
|realplksr 3x         |    2.21|  0.4523|    0.47 GB| 7,377,563|
|esrgan 3x            |    1.92|  0.5200|    1.46 GB|16,661,059|
|swinir_s 3x          |    1.11|  0.9035|    1.73 GB|   918,267|
|srformer_light 3x    |    1.10|  0.9103|    1.56 GB|   861,387|
|atd_light 3x         |    1.06|  0.9400|    3.67 GB|   759,699|
|swinir_m 3x          |    0.71|  1.4150|    3.12 GB|11,937,127|
|hat_s 3x             |    0.44|  2.2861|   11.55 GB|20,809,435|
|srformer 3x          |    0.28|  3.5093|    3.90 GB|10,580,431|
|dat_2 3x             |    0.27|  3.7038|    4.93 GB|11,249,059|
|atd 3x               |    0.27|  3.7226|    7.98 GB|20,297,857|
|hat_l 3x             |    0.23|  4.4080|   11.63 GB|40,883,503|
|hat_m 3x             |    0.23|  4.4084|   11.63 GB|40,883,503|
|swinir_l 3x          |-       |-       |-       |-         |

### 2x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 2x |  777.54|  0.0013|    0.09 GB|    45,156|
|ultracompact 2x      |  155.03|  0.0065|    0.19 GB|   304,716|
|compact 2x           |   82.20|  0.0122|    0.19 GB|   600,652|
|span 2x              |   61.55|  0.0162|    1.15 GB| 2,221,140|
|realcugan 2x         |   34.59|  0.0289|    1.54 GB| 1,284,598|
|esrgan_lite 2x       |    6.49|  0.1541|    0.76 GB| 5,011,907|
|omnisr 2x            |    4.89|  0.2045|    1.37 GB|   784,604|
|plksr 2x             |    2.65|  0.3777|    0.43 GB| 5,530,316|
|realplksr 2x         |    2.21|  0.4518|    0.43 GB| 7,368,908|
|esrgan 2x            |    1.96|  0.5109|    0.98 GB|16,661,059|
|swinir_s 2x          |    1.12|  0.8963|    1.69 GB|   910,152|
|atd_light 2x         |    1.07|  0.9310|    3.63 GB|   753,204|
|srformer_light 2x    |    1.01|  0.9860|    1.53 GB|   853,272|
|swinir_m 2x          |    0.72|  1.3940|    3.11 GB|11,752,487|
|hat_s 2x             |    0.44|  2.2797|   11.52 GB|20,624,795|
|swinir_l 2x          |    0.39|  2.5453|    4.17 GB|27,976,131|
|srformer 2x          |    0.28|  3.5439|    3.86 GB|10,395,791|
|dat_2 2x             |    0.27|  3.6647|    4.90 GB|11,064,419|
|atd 2x               |    0.27|  3.7195|    7.93 GB|20,113,217|
|hat_m 2x             |    0.23|  4.4003|   11.59 GB|40,698,863|
|hat_l 2x             |    0.23|  4.4007|   11.59 GB|40,698,863|

### 1x scale
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 1x |  759.41|  0.0013|    0.07 GB|    43,203|
|ultracompact 1x      |  156.31|  0.0064|    0.17 GB|   299,523|
|compact 1x           |   82.79|  0.0121|    0.17 GB|   595,459|
|span 1x              |   61.36|  0.0163|    1.13 GB| 2,217,243|
|esrgan_lite 1x       |    6.65|  0.1503|    0.74 GB| 5,002,659|
|omnisr 1x            |    4.89|  0.2047|    1.35 GB|   779,411|
|plksr 1x             |    2.65|  0.3776|    0.41 GB| 5,525,123|
|realplksr 1x         |    2.21|  0.4528|    0.41 GB| 7,363,715|
|esrgan 1x            |    1.98|  0.5043|    0.96 GB|16,624,131|
|swinir_s 1x          |    1.11|  0.9029|    1.67 GB|   905,283|
|srformer_light 1x    |    1.10|  0.9091|    1.51 GB|   848,403|
|atd_light 1x         |    1.08|  0.9293|    3.61 GB|   749,307|
|swinir_m 1x          |    0.72|  1.3983|    3.10 GB|11,604,775|
|hat_s 1x             |    0.44|  2.2752|   11.50 GB|20,477,083|
|swinir_l 1x          |    0.39|  2.5523|    4.16 GB|27,976,131|
|srformer 1x          |    0.29|  3.5055|    3.84 GB|10,248,079|
|dat_2 1x             |    0.27|  3.6527|    4.88 GB|10,916,707|
|atd 1x               |    0.27|  3.7178|    7.91 GB|19,965,505|
|hat_m 1x             |    0.23|  4.3957|   11.57 GB|40,551,151|
|hat_l 1x             |    0.23|  4.4004|   11.57 GB|40,551,151|
|realcugan 1x         |-       |-       |-       |-         |

## By Architecture
### atd
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd 4x               |    0.27|  3.7423|    7.94 GB|20,260,929|
|atd 3x               |    0.27|  3.7226|    7.98 GB|20,297,857|
|atd 2x               |    0.27|  3.7195|    7.93 GB|20,113,217|
|atd 1x               |    0.27|  3.7178|    7.91 GB|19,965,505|

### atd_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|atd_light 4x         |    1.09|  0.9181|    3.72 GB|   768,792|
|atd_light 3x         |    1.06|  0.9400|    3.67 GB|   759,699|
|atd_light 2x         |    1.07|  0.9310|    3.63 GB|   753,204|
|atd_light 1x         |    1.08|  0.9293|    3.61 GB|   749,307|

### compact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|compact 4x           |   78.48|  0.0127|    0.27 GB|   621,424|
|compact 3x           |   81.40|  0.0123|    0.22 GB|   609,307|
|compact 2x           |   82.20|  0.0122|    0.19 GB|   600,652|
|compact 1x           |   82.79|  0.0121|    0.17 GB|   595,459|

### dat_2
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|dat_2 4x             |    0.27|  3.7208|    4.98 GB|11,212,131|
|dat_2 3x             |    0.27|  3.7038|    4.93 GB|11,249,059|
|dat_2 2x             |    0.27|  3.6647|    4.90 GB|11,064,419|
|dat_2 1x             |    0.27|  3.6527|    4.88 GB|10,916,707|

### esrgan
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan 4x            |    1.86|  0.5365|    2.53 GB|16,697,987|
|esrgan 3x            |    1.92|  0.5200|    1.46 GB|16,661,059|
|esrgan 2x            |    1.96|  0.5109|    0.98 GB|16,661,059|
|esrgan 1x            |    1.98|  0.5043|    0.96 GB|16,624,131|

### esrgan_lite
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|esrgan_lite 4x       |    6.01|  0.1665|    1.31 GB| 5,021,155|
|esrgan_lite 3x       |    6.32|  0.1582|    0.79 GB| 5,011,907|
|esrgan_lite 2x       |    6.49|  0.1541|    0.76 GB| 5,011,907|
|esrgan_lite 1x       |    6.65|  0.1503|    0.74 GB| 5,002,659|

### hat_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_l 4x             |    0.23|  4.4138|   11.68 GB|40,846,575|
|hat_l 3x             |    0.23|  4.4080|   11.63 GB|40,883,503|
|hat_l 2x             |    0.23|  4.4007|   11.59 GB|40,698,863|
|hat_l 1x             |    0.23|  4.4004|   11.57 GB|40,551,151|

### hat_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_m 4x             |    0.23|  4.4179|   11.67 GB|40,846,575|
|hat_m 3x             |    0.23|  4.4084|   11.63 GB|40,883,503|
|hat_m 2x             |    0.23|  4.4003|   11.59 GB|40,698,863|
|hat_m 1x             |    0.23|  4.3957|   11.57 GB|40,551,151|

### hat_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|hat_s 4x             |    0.44|  2.2884|   11.60 GB|20,772,507|
|hat_s 3x             |    0.44|  2.2861|   11.55 GB|20,809,435|
|hat_s 2x             |    0.44|  2.2797|   11.52 GB|20,624,795|
|hat_s 1x             |    0.44|  2.2752|   11.50 GB|20,477,083|

### omnisr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|omnisr 4x            |    4.87|  0.2052|    1.45 GB|   805,376|
|omnisr 3x            |    4.88|  0.2047|    1.40 GB|   793,259|
|omnisr 2x            |    4.89|  0.2045|    1.37 GB|   784,604|
|omnisr 1x            |    4.89|  0.2047|    1.35 GB|   779,411|

### plksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|plksr 4x             |    2.64|  0.3786|    0.51 GB| 5,551,088|
|plksr 3x             |    2.65|  0.3775|    0.46 GB| 5,538,971|
|plksr 2x             |    2.65|  0.3777|    0.43 GB| 5,530,316|
|plksr 1x             |    2.65|  0.3776|    0.41 GB| 5,525,123|

### realcugan
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realcugan 4x         |   26.81|  0.0373|    1.93 GB| 1,406,812|
|realcugan 3x         |   16.34|  0.0612|    3.43 GB| 1,286,326|
|realcugan 2x         |   34.59|  0.0289|    1.54 GB| 1,284,598|
|realcugan 1x         |-       |-       |-       |-         |

### realplksr
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|realplksr 4x         |    2.21|  0.4520|    0.52 GB| 7,389,680|
|realplksr 3x         |    2.21|  0.4523|    0.47 GB| 7,377,563|
|realplksr 2x         |    2.21|  0.4518|    0.43 GB| 7,368,908|
|realplksr 1x         |    2.21|  0.4528|    0.41 GB| 7,363,715|

### span
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|span 4x              |   60.53|  0.0165|    1.23 GB| 2,236,728|
|span 3x              |   61.22|  0.0163|    1.19 GB| 2,227,635|
|span 2x              |   61.55|  0.0162|    1.15 GB| 2,221,140|
|span 1x              |   61.36|  0.0163|    1.13 GB| 2,217,243|

### srformer
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer 4x          |    0.28|  3.5195|    3.95 GB|10,543,503|
|srformer 3x          |    0.28|  3.5093|    3.90 GB|10,580,431|
|srformer 2x          |    0.28|  3.5439|    3.86 GB|10,395,791|
|srformer 1x          |    0.29|  3.5055|    3.84 GB|10,248,079|

### srformer_light
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|srformer_light 4x    |    1.09|  0.9134|    1.61 GB|   872,748|
|srformer_light 3x    |    1.10|  0.9103|    1.56 GB|   861,387|
|srformer_light 2x    |    1.01|  0.9860|    1.53 GB|   853,272|
|srformer_light 1x    |    1.10|  0.9091|    1.51 GB|   848,403|

### superultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|superultracompact 4x |  556.04|  0.0018|    0.23 GB|    52,968|
|superultracompact 3x |  729.16|  0.0014|    0.14 GB|    48,411|
|superultracompact 2x |  777.54|  0.0013|    0.09 GB|    45,156|
|superultracompact 1x |  759.41|  0.0013|    0.07 GB|    43,203|

### swinir_l
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_l 4x          |    0.39|  2.5767|    4.25 GB|28,013,059|
|swinir_l 3x          |-       |-       |-       |-         |
|swinir_l 2x          |    0.39|  2.5453|    4.17 GB|27,976,131|
|swinir_l 1x          |    0.39|  2.5523|    4.16 GB|27,976,131|

### swinir_m
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_m 4x          |    0.71|  1.4173|    3.19 GB|11,900,199|
|swinir_m 3x          |    0.71|  1.4150|    3.12 GB|11,937,127|
|swinir_m 2x          |    0.72|  1.3940|    3.11 GB|11,752,487|
|swinir_m 1x          |    0.72|  1.3983|    3.10 GB|11,604,775|

### swinir_s
640x480 3 channel input, fp32, 1 warmup + 5 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|swinir_s 4x          |    1.11|  0.9006|    1.78 GB|   929,628|
|swinir_s 3x          |    1.11|  0.9035|    1.73 GB|   918,267|
|swinir_s 2x          |    1.12|  0.8963|    1.69 GB|   910,152|
|swinir_s 1x          |    1.11|  0.9029|    1.67 GB|   905,283|

### ultracompact
640x480 3 channel input, fp32, 1 warmup + 250 runs averaged
|Name|FPS|sec/img|VRAM|Params|
|:-|-:|-:|-:|-:|
|ultracompact 4x      |  141.35|  0.0071|    0.27 GB|   325,488|
|ultracompact 3x      |  152.16|  0.0066|    0.22 GB|   313,371|
|ultracompact 2x      |  155.03|  0.0065|    0.19 GB|   304,716|
|ultracompact 1x      |  156.31|  0.0064|    0.17 GB|   299,523|