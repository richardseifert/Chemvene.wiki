Chemvene has a suite of methods for quickly visualizing all aspects of the chemical model. The powerhouse of this are the `get_quant` and `profile_quant` methods, which can be used to produce 2-D contour maps of any of the model quantities as well as combined quantities like ,e.g.,`n(HCO+)/n(CO)` or `Tgas/Tdust`.

In addition to this, there are a number of 1-D visualization methods for plotting, column density, optical depth, etc. for different species.

Below is an overview of how to produce model visualizations with Chemvene. Examples are shown using the test model included with this repository. You can load the test model like this:
```
# Loading test_model
from chemvene import chem_mod, __path__ 
cmod = chem_mod(__path__[0]+'/test_files/test_model', base_dir = __path__[0]+'/test_files/')
```
# 2-D Visualizations with `profile_quant`

`profile_quant` can be used to make quick visualizations of model quantities, and has a lot of optional arguments to make presentable visualizations. Depending on the quantity you're displaying, up to 2 arguments are required: (1) the quantity and (2) the time step.

### Abundances
```
cmod.profile_quant('H3+',time=5e5) 
```
[[images/h3p_abund.png]]

### Physical Quantities
```
cmod.profile_quant('Tgas',cmap='magma') 
```

### Radiation Fields
```
cmod.profile_quant('uv_intphot')
```

### Reaction Rates


```
ax = cmod.profile_quant('H3+',time=5e5)                                                                                                                                              
ax.set_title('n(H$_3^+$) / n(H)') 
```





## Using `get_quant` in conjunction with `profile_quant`:

## Making prettier plots with `profile_quant`:

### Colorbar Options

* `cmap`
* `log`
* `vmin`
* `vmax`
* `levels`
* `nticks`



### Y-Axis Options

* `yaxis='z'`
* `yaxis='z/r'`
* `yaxis='zone'`

### Diagnostic Options

* `yaxis='zone'`
* `plot_grid=True`

## Using `get_quant` for custom visualizations:



# 1-D Visualizations