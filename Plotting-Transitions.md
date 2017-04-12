
__sRm__ contains methods to allow the user to view graphical representations of SRM-MS data. 

To plot a single transition;

```R
> plotSRM(SRMdata, 10)
```
![srm](https://github.com/wilsontom/sRm/blob/master/inst/images/plot_srm.jpeg)

The second argument of the method, is the index for the transition you want to plot. The index of each transition can be found in the `index` slot. 

```R
> head(SRMdata@index)
[1] "Q1: 153.01 --> Q3: 65.271 (-)"  "Q1: 153.01 --> Q3: 67.232 (-)" 
[3] "Q1: 153.01 --> Q3: 109.094 (-)" "Q1: 153.08 --> Q3: 81.354 (-)" 
[5] "Q1: 153.08 --> Q3: 108.161 (-)" "Q1: 153.08 --> Q3: 109.193 (-)"
```

It is also possible to plot a combined transition. A `combined transition` is a Total Ion representation of all Q3 (product) ions which originated from the same Q1 (parent) ions. 

A separate object is first created using the `combineTransitions-method`

```R
> SRMdata_combined <- combineTransitions(SRMdata)
> head(names(SRMdata_combined))
[1] "Q1: 136.055 -> Q3: 65.014//80.292//108.19" 
[2] "Q1: 153.01 -> Q3: 65.271//67.232//109.094" 
[3] "Q1: 153.08 -> Q3: 81.354//108.161//109.193"
[4] "Q1: 163.051 -> Q3: 91.242//93.114//119.137"
[5] "Q1: 164.029 -> Q3: 72.277//77.266//105.234"
[6] "Q1: 167.085 -> Q3: 69.384//124.185//150.13"

> plotAll(SRMdata_combined, 10)
```
![all](https://github.com/wilsontom/sRm/blob/master/inst/images/plot_all.jpeg)








