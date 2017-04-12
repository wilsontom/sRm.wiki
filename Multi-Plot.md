__multiPlot__ is a nice graphical representation of multiple transitions.

```R
plotMulti(SRMdata, idn = c(70:72), labels = NULL)
```
![multi1](https://github.com/wilsontom/sRm/blob/master/inst/images/plot_multi_1.jpeg)

By default the point of maximum intensity for each transition is where the default label is placed. The default label is the the Q1 and Q3 m/z; ie `Q1: 167.096 // Q3:124.152`

The index's passed to `plotMulti` (__`idn`__) are simply the positions in the `SRMdata@peaks` of the desired transitions. 

If character strings are passed the the `labels` argument, then these labels will be used instead of the default labels;

```R
plotMulti(SRMdata, idn = c(70:72), labels = c("B", "C", "A"))
```
![multi2](https://github.com/wilsontom/sRm/blob/master/inst/images/plot_multi_2.jpeg)


