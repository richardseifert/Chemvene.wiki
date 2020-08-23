Chemvene has a suite of methods for quickly visualizing all aspects of the chemical model. The powerhouse of this are the `get_quant` and `profile_quant` methods, which can be used to produce 2-D contour maps of any of the model quantities as well as combined quantities like ,e.g.,`n(HCO+)/n(CO)` or `Tgas/Tdust`.

In addition to this, there are a number of 1-D visualization methods for plotting, column density, optical depth, etc. for different species.

Below is an overview of how to produce model visualizations with Chemvene. Examples are shown using the test model included with this repository. You can load the test model like this:
```
# Loading test_model
from chemvene import chem_mod, __path__ 
cmod = chem_mod(__path__[0]+'/test_files/test_model', base_dir = __path__[0]+'/test_files/')
```
# 2-D Visualizations with `profile_quant`

[[images/h3p_abund.png]]

## Using `get_quant` in conjunction with `profile_quant`:

## Making prettier plots with `profile_quant`:

## Using `get_quant` for custom visualizations:



# 1-D Visualizations