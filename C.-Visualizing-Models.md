Chemvene has a suite of methods for quickly visualizing all aspects of the chemical model. The powerhouse of this are the `get_quant` and `profile_quant` methods, which can be used to produce 2-D contour maps of any of the model quantities as well as combined quantities like ,e.g.,`n(HCO+)/n(CO)` or `Tgas/Tdust`.

In addition to this, there are a number of 1-D visualization methods for plotting column density, optical depth, etc. for different species.

Below is an overview of how to produce model visualizations with Chemvene. Examples are shown using the test model included with this repository. You can load the test model like this:
```
# Loading test_model
from chemvene import chem_mod, __path__ 
cmod = chem_mod(__path__[0]+'/test_files/test_model', base_dir = __path__[0]+'/test_files/')
```
# 2-D Visualizations with `profile_quant`

`profile_quant` can be used to make quick visualizations of model quantities, and has a lot of optional arguments to make presentable visualizations. Depending on the quantity you're displaying, up to 2 arguments are required: (1) the quantity and (2) the time step.

* **Abundances** (e.g. H3+)
> Abundances are computed at each time step, so when plotting abundance profiles, a time must be provided. Chemvene will display abundances for the time step closest to the requested time. Here's an example to quickly display the H3+ abundance from the test model near a disk age of 0.5 Myr:
> ```
> cmod.profile_quant('H3+',time=5e5) 
> ```
> [[images/h3p_abund.png]]

* **Physical Quantities** (e.g. Tdust)
> The physical model is static, so a time a is not required when plotting physical quantities. Here's an example plotting Tdust. The `cmap` argument can be used to specify a colormap!
> ```
> cmod.profile_quant('Tdust',cmap='inferno') 
> ```
> [[images/Tdust.png]]

* **Radiation Fields** (e.g. integrated xrays)
> Radiation models are also static and don't require a time to be specified when plotting. However, radiation fields store a spectrum at each disk location, so a wavelength/energy value or other option must be specified when plotting radiation fields. Here's an example plotting the integrated xray photon flux (`intphot`) for the test model. Another option is integrated energy flux `interg`, or a wavelength/energy value can be specified instead. In this example, the `levels` argument specifies how many contour levels to use!
> ```
> cmod.profile_quant('xray_intphot',cmap='Spectral_r',levels=100)
> ```
> [[images/xray_intphot.png]]

## Making Plots Prettier!

```
ax = cmod.profile_quant('H3+',time=5e5)
ax.set_title('n(H$_3^+$) / n(H)') 
```

### Colorbar Options

* `cmap` - Default `viridis`. Colormap to use.
* `levels` - Default `25`. Number of contour levels.
* `log` - Default `True`. If `True`, use log-space contours, otherwise use linear contours.
* `vmin` - Default is minimum of quantity. Value corresponding to lowest colormap color.
* `vmax` - Default is maximum of quantity. Value corresponding to highest colormap color.
* `nticks` - Default `10`. Number of colorbar tick labels to display.

```
ax = cmod.profile_quant('nH(gr)',time=5e5,
                         cmap='YlGnBu',levels=50,
                         vmin=1e1,vmax=1e6,nticks=6)
ax.set_title('n(H(gr)) (cm$^{-3}$)')
```

```
ax = cmod.profile_quant('Tgas',log=False,
                         cmap='inferno',levels=12,
                         vmin=10,vmax=110,nticks=11)
ax.set_title('T$_{dust}$ (K)')
```



### Y-Axis Options

* `yaxis='z'` - Y-axis is Z, in AU.
* `yaxis='z/r'` - Y-axis is Z/R, unitless.
* `yaxis='zone'` - Y-axis is height zone. Proxy for Z/R, useful for diagnostics.

### Diagnostic Options

* `yaxis='zone'`
* `plot_grid=True`

## Using `get_quant` in conjunction with `profile_quant`:

## Using `get_quant` for custom visualizations:



# 1-D Visualizations