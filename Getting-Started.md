
To open SRM-MS data files;

```R
library(sRm)
SRMdata <- openSRMfile(system.file("extdata/example_file.mzML",package = "sRm"))
```

The `show-method` for the imported data returns basic file information. 

```R
> SRMdata

File ID :  BVW1AMD3
 
Acquisition Date :  2016-10-29
 
Total Acquisition Time :  19.02 mins
 
-----Transition Data-----
99 SRM Transitions measured
33 Unique Q1 (parent) Ions
99 Unique Q3 (product) Ions
```

The `meta-method` returns information on the instrument and data conversion processing.

```R
> meta(SRMdata)

File ID :  BVW1AMD3
 
Instrument :  Thermo Electron instrument model
 
Instrument Model :  TSQ Quantum Ultra EMR
 
Instrument Serial Number :  TQU01681
 
Precision: 
Time Array : 64 bit Float
Intensity Array : 64 bit Float

Compression : no compression
 
Conversion Schema : http://psi.hupo.org/ms/mzml http://psidev.info/files/ms/mzML/xsd/mzML1.1.0.xsd
```