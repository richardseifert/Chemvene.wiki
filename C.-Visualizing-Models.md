Chemvene has a suite of methods for quickly visualizing all aspects of the chemical model. The powerhouse of this are the `get_quant` and `profile_quant` methods, which can be used to produce 2-D contour maps of any of the model quantities as well as combined quantities like ,e.g.,`n(HCO+)/n(CO)` or `Tgas/Tdust`.

In addition to this, there are a number of 1-D visualization methods for plotting column density, optical depth, etc. for different species.

Below is an overview of how to produce model visualizations with Chemvene. Examples are shown using the test model included with this repository. You can load the test model like this:
```
# Loading test_model
from chemvene import chem_mod, __path__ 
cmod = chem_mod(__path__[0]+'/test_files/test_model', base_dir = __path__[0]+'/test_files/')
```

* [Overview](#2-d-visualizations-with-profile_quant)
* [Adding Annotations](#annotating-profiles)
* [Customizing Colorbar](#colorbar-options)
* [Changing Axes](#y-axis-options)

# 2-D Visualizations with `profile_quant`

`profile_quant` can be used to make quick visualizations of model quantities, and has a lot of optional arguments to make presentable visualizations. Depending on the quantity you're displaying, up to 2 arguments are required: (1) the quantity and (2) the time step.

* **Abundances** (e.g. H3+)

Abundances are computed at each time step, so when plotting abundance profiles, a time must be provided. Chemvene will display abundances for the time step closest to the requested time. Also, a shortcut for plotting _number density_ (cm^-3) of a species instead of its abundance (per H atom), you can add a 'n' before the species name.

> Here's an example to quickly display the H3+ abundance from the test model near a disk age of 0.5 Myr:
> ```
> cmod.profile_quant('H3+',time=5e5) 
> ```
> [[images/h3p_abund.png]]

* **Physical Quantities** (e.g. Tdust)

The physical model is static, so a time is not required when plotting physical quantities.

> Here's an example plotting Tdust. The `cmap` argument can be used to specify a colormap!
> ```
> cmod.profile_quant('Tdust',cmap='inferno') 
> ```
> [[images/Tdust.png]]

* **Radiation Fields** (e.g. integrated xrays)

Radiation models are also static and don't require a time to be specified when plotting. However, radiation fields store a spectrum at each disk location, so a wavelength/energy value or other option must be specified when plotting radiation fields. 

> Here's an example plotting the integrated xray photon flux (`intphot`) for the test model. Another option is integrated energy flux `interg`, or a wavelength/energy value can be specified instead. In this example, the `levels` argument specifies how many contour levels to use!
> ```
> cmod.profile_quant('xray_intphot',cmap='Spectral_r',levels=100)
> ```
> [[images/xray_intphot.png]]

## Annotating Profiles
[\[Top\]](#2-d-visualizations-with-profile_quant)

The `profile_quant` method returns the matplotlib axes object that can be used to set a title, change axes labels, etc.

> Here's an example plotting atomic H density, with a title.
> ```
> ax = cmod.profile_quant('nH',time=5e5,cmap='Reds',levels=15)
> ax.set_title('n(H) (cm$^{-3}$)') 
> ```
> [[images/h_dens.png]]

### Colorbar Options
[\[Top\]](#2-d-visualizations-with-profile_quant)

In addition to the `cmap` and `levels` arguments, there are a number of arguments that can be passed to `profile_quant` to customize the contour map and colorbar:

* `cmap` - Default `viridis`. Colormap to use. See a full list of matplotlib colormaps [here!](https://matplotlib.org/3.1.0/tutorials/colors/colormaps.html)
* `levels` - Default `25`. Number of contour levels.
* `log` - Default `True`. If `True`, use log-space contours, otherwise use linear contours.
* `vmin` - Default is minimum of quantity. Value corresponding to lowest colormap color.
* `vmax` - Default is maximum of quantity. Value corresponding to highest colormap color.
* `nticks` - Default `10`. Number of colorbar tick labels to display.

> Here's an example using `vmin`, `vmax`, and `nticks` plot density of H atoms frozen on grains with well-spaced colorbar ticks.
> ```
> ax = cmod.profile_quant('nH(gr)',time=5e5,
>                          cmap='YlGnBu',levels=50,
>                          vmin=1e1,vmax=1e6,nticks=6)
> ax.set_title('n(H(gr)) (cm$^{-3}$)')
> ```
> [[images/hgr_dens.png]]

> Here's an example using `log=False` to plot gas temperature on a linear scale.
> ```
> ax = cmod.profile_quant('Tgas',log=False,
>                         cmap='YlOrRd_r',levels=19,
>                         vmin=10,vmax=100,nticks=10)
> ax.set_title('T$_{gas}$ (K)')
> ```
> [[images/Tgas_lin.png]]


### Y-Axis Options
[\[Top\]](#2-d-visualizations-with-profile_quant)


* `yaxis='z'` - Y-axis is Z, in AU.
* `yaxis='z/r'` - Y-axis is Z/R, unitless.
* `yaxis='zone'` - Y-axis is height zone. Proxy for Z/R, useful for diagnostics.

> Here's an example plotting integrated UV flux in erg/s/cm^2 with `yaxis='z/r'`:
> ```
> ax = cmod.profile_quant('uv_interg',cmap='Spectral_r',
>                         yaxis='z/r',levels=35,
>                         vmin=1e-22,vmax=1e2,nticks=7)
> ax.set_title('F$_{UV}$ (erg s$^{-1}$ cm$^{-2}$)')
> ```
> [[images/uv_interg.png]]


### Diagnostic Options
[\[Top\]](#2-d-visualizations-with-profile_quant)


* `yaxis='zone'`
* `plot_grid=True`

> Here's an example plotting density. 
> ```
> fig,axs = plt.subplots(1,2,figsize=(11,5))
> cmod.profile_quant('rho',ax=axs[0],cmap='Greens',
>                    plot_grid=True,cbar=False,
>                    vmin=1e-18,vmax=1e-12,nticks=7)
> cmod.profile_quant('rho',ax=axs[1],cmap='Greens',
>                    plot_grid=True,yaxis='zone',
>                    vmin=1e-18,vmax=1e-12,nticks=7)
> axs[0].set_xticks([10,20,30,40])
> axs[1].set_yticks(list(range(1,22,2)))
> axs[0].set_title('$\\rho$ (g cm$^{-3}$)')
> axs[1].set_title('$\\rho$ (g cm$^{-3}$)')
> ```
> [[images/rho.png]]



## Using `get_quant` in conjunction with `profile_quant`:

## Using `get_quant` for custom visualizations:



# 1-D Visualizations