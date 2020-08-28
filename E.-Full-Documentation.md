#### chemvene.chem_mod.get_quant(`quant`, `time=0`, `mask=None`, `fmt='numpy'`)
> `quant` - String (for integer, for reaction rates) of the quantity to be retrieved.
>> For abundances, e.g. `'H3+'`, `'nH(gr)'`, `'He'`, etc.
>>
>> For physical model, e.g. `'rho'`, `'Tgas'`, etc.
>>
>> For radiation fields, e.g. `'uv'`, `'xray_intphot'`, `'uv_interg'`, etc.
>>
>> For reaction rates, provide reaction ID from rreacs file, e.g. `1234`, `2131`, etc.
>
> `time` - Time in yr to retrieve quant at. `time` is only used for non-static model quantites; abundances and reaction rates. The timestep used will be the one closest to the time provided. Default is `time=0`, which will load `quant` for the first time step.
>
> `mask` - Boolean array for retrieving `quant` at targeted locations in the disk. `mask` is primarily used internally via the `set_quant` and `set_all` methods.
>
> `fmt` - Output format of retrieved quantity. Default is `'numpy'`
>> Options:
>>
>> `'numpy'` - returns the requested quantity as a 1-D numpy.ndarray, compatible with the `profile_quant` method.
>>
>> `'pandas'` - returns the requested quantity as a pandas. , also compatible with `profile_quant`.
>>
>> `'contour_arr'` - returns the requested quantity as a 2-D numpy.ndarray, compatible with matplotlib contour and imshow functions.

#### chemvene.chem_mod.profile_quant(`quant`, `time=0`, `xscale='linear'`, `yscale='linear'`, `'yaxis'='z'`, `fill=True`, `cmap='viridis'`, `colors=None`, `vmin=None`, `vmax=None`, `log=True`, `levels=25`, `nticks=15`, `ax=None`, `cax=None`, `cbar=True`, `cbar_orient='vertical'`, `return_artist=False`, `**kwargs`)
> `quant` - String (for integer, for reaction rates) of the quantity to be retrieved.
>
> `time` - Time in yr to retrieve quant at. `time` is only used for non-static model quantites; abundances and reaction rates. The timestep used will be the one closest to the time provided. Default is `time=0`, which will load `quant` for the first time step.
>
> _Axis options:_
>
> `xscale` - Scale to use for the x-axis. Default is `'linear'`, the other option is `'log'` for a log-scale x-axis.
>
> `yscale` - Scale to use for the y-axis. Default is `'linear'`, the other option is `'log'` for a log-scale y-axis.
>
> `yaxis` - Spatial quantity to use for y-axis of the disk profile. Default is `'z'`.
>> Options:
>>
>> `'z'` - Y-axis is Z, in AU. This is default.
>>
>> `'z/r'` - Y-axis is unitless Z/R.
>>
>> `'zone'` - Y-axis is the height zone from the model. This is useful as a diagnostic for identifying problematic zones, etc.
>
> _Contour Options:_
>
> `fill` - Default `True`. When `True`, matplotlib.pyplot.contourf is used to produce filled contours. When `False`, matplotlib.pyplot.contour is used to plot unfilled contours.
>
> `cmap` - Colormap to use for contours. Default is `'viridis'`. If `fill=False` and `colors` is provided, `cmap` will be ignored.
>
> `colors` - Scalar or list of colors to use for unfilled contour lines. Only used if `fill=False`. Default `None`. If `colors=None`, `cmap` will be used for contour line colors.
>
> `vmin` - Minimum value used for colormap normalization. Default will be the minimum value of the quantity being plotted.
>
> `vmax` - Maximum value used for colormap normalization. Default will be the maximum value of the quantity being plotted.
>
> `log` - When `True`, contours will be colored in log-space. When `False`, contours are colored in linear space. Default `True`.
>
> `levels` - Integer or 1-D array-like. Default `25`.
>> _Integer:_ When an integer is passed, it defines the number of contours to plot between `vmin` and `vmax`, and contours are evenly spaced in linear space or log-space according to the value of `log`.
>>
>> _1-D array-like:_ When an array is passed, it defines specific contour levels to be plotted. The number of contours to be plotted is the length of `levels` and the value of each contour is determined by the values in `levels`.
>
> _Plot Axes Options:_
>
> `ax` - Default `None`. matplotlib.axes.Axes object on which to plot the contour map. if none is provided, a matplotlib figure and axes are created.
>
> `cax` - Default `None`. matplotlib.axes.Axes object on which to display the colorbar. If none is provided, a default colorbar axes will be created by matplotlib.
>
> `cbar` - Boolean whether or not to display a colorbar. Default `True`.
>
> `nticks` - Number of ticklabels to display on the colorbar. Default `10`.
>
> `cbar_orient` - Orientation of the colorbar. Default is `'vertical'`. Alternative is `'horizontal'`.
>
> `return_artist` - 
> 
> `**kwargs` - Additional keyword arguments accepted by either [matplotlib.pyplot.contourf](https://matplotlib.org/3.3.1/api/_as_gen/matplotlib.pyplot.contourf.html) (when `fill=True`) or [matplotlib.pyplot.contour](https://matplotlib.org/3.3.1/api/_as_gen/matplotlib.pyplot.contour.html#matplotlib.pyplot.contour) (when `fill=False`)