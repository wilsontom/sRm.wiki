
To open SRM-MS data files;

```R
library(sRm)
SRMdata <- openSRMfile("filename.mzML")
```

The `show-method` for the imported data returns basic file information. 

```R
> SRMdata

File ID :  Calibrant-Mix-D2
 
Acquisition Date :  2016-04-02
 
Total Acquisition Time :  19.02 mins
 
-----Transition Data-----
78 SRM Transitions measured
26 Unique Q1 (parent) Ions
78 Unique Q3 (product) Ions
```

The `meta-method` returns information on the instrument and data conversion processing.

```R
> meta(SRMdata)

File ID :  Calibrant-Mix-D2

Instrument :  Thermo Electron instrument model
 
Instrument Model :  TSQ Quantum Ultra EMR
 
Instrument Serial Number :  TQU01681
 
Precision: 
Time Array : 64 bit Float
Intensity Array : 64 bit Float

Compression : no compression
 
Conversion Schema : http://psi.hupo.org/ms/mzml http://psidev.info/files/ms/mzML/xsd/mzML1.1.0.xsd
```