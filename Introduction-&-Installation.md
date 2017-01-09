
### Introduction

__sRm__ is a basic parser for selective reaction monitoring (SRM) mass spectrometry (MS) data. SRM-MS which is acquired using triple quadrupole (QQQ) instruments uses a data structure which is based on chromatographic data. For example in a conventional LC-MS profile raw data is stored as a matrix of m/z and intensity for each scan. In SRM-MS experiments, a SRM transition is unique scan filter and the instruments switches between these SRM filters for the duration of acquisition. The end result is that for each SRM transition/filter there is a matrix of Rt and intensity. 

SRM-MS `.RAW` (Thermo Scientific) is retained in `.mzML` files during conversion with [msconvert](http://proteowizard.sourceforge.net/tools.shtml).  __sRm__ parses encoded chromatographic data into a simple `S4` object. A series of plotting methods can then be used to visually examine the data. 


### Installation

To install directly from GitHub;

```R
install.packages("devtools")
devtools::install_github("wilsontom/sRm")
```

To install from source;

```sh
git clone https://github.com/wilsontom/sRm
R CMD build sRm
R CMD INSTALL sRm_0.0.99_tar.gz
```



