## Loading a Model

Loading a model with Chemvene is done by making an instance of the chem_mod class. The only required input is the path to the chemical model run, but optionally you can also supply an alternative chemical code directory:

```
from chemvene import chem_mod

cmod = chem_mod('path/to/myChemicalModel') #By default, chemical code directory used is the one set with set_base_dir.
# OR
cmod = chem_mod('path/to/myChemicalModel',base_dir='path/to/alternativeChemDir/')
```

This repository includes a small, very simple example model for unit testing. If you don't have a chemical model or you need to troubleshoot, this model can be loaded like this:

```
from chemvene import chem_mod, __path__

cmod = chem_mod(__path__[0]+'/test_files/test_model', base_dir = __path__[0]+'/test_files/')
```

## Loading Model Quantities

For most applications of Chemvene, _the user does not need to worry about explicitly loading quantities_ you want to visualize/manipulate; **Chemvene will dynamically load quantities as they are needed**. But if you want to know more about how Chemvene handles model data or need to troubleshoot, below is a brief overview of Chemvene's methods for reading and storing chemical model quantities!

***


Model quantities are split into 4 categories:

* _**Physical Quantities**_ - Define the shape of the model (R,Z grid points) as well as physical attributes of the disk at each location (e.g. density and temperature)
* _**Chemical Abundances**_ - in per H atom at each location in the disk and at each time step.
* _**Reaction Rates**_ - in per s at each location in the disk and at each time step.
* _**Radiation Fields**_ - phot/s/cm^2 spectrum at each location in the disk for various input fields (e.g. uv, xray)

Model quantities are loaded dynamically when they are needed, and in most cases **_do not require explicit loading by the user_**. However, there are methods for explicitly loading model quantities and they are explained below.

### Loading Physical Model

The physical model is fully loaded when you instantiate the chemical model, so no extra work is needed to load things like density, gas & dust temperatures, R and Z coordinates, etc. To see the available physical model quantities, you can try the following:

```
print(cmod.phys.columns)
```

### Loading Abundances

Abundances are stored in two ways: (1) The chemical code stores abundances in output `*.rout` files which contain abundances for all species at all time steps for a given radius. These files are big, and expensive to navigate, so (2) Chemvene stores loaded abundances in `limefg_*/` folders which contain abundances for a single species with files separated by time step. This speeds up all subsequent loading of that species' abundances.

There are three methods for explicitly loading abundances for a given species (`grab_mol` is preferred):

* ``read_mol(strmol,[write=False])`` - Reads abundances for the given species (string ``strmol``, e.g. 'HCO+') directly from *.rout files. This method takes the longest, and will be called the first time a species is loaded for a given chemical model. If ``write`` is ``True``, abundances will be written to ``limefg_{strmol}`` (e.g. ``limefg_HCO+/``) for quicker loading in the future.

* ``load_mol(strmol,[times=None,write=True])`` - Loads abundances for the given species from ``limefg_{strmol}`` if it exists. Optional `times` argument can be provided to load abundances only at specified time steps. If ``limefg_{strmol}`` is not found, abundances will be loaded with ``read_mol`` instead, and condensed abundance files will be written according to the value of the ``write`` argument.

* ``grab_mol(strmol,times=None,*args,**kwargs)`` - This method will call ``load_mol`` if abundances are not already loaded for the requested species. If abundances have already been loaded, this method does nothing. `grab_mol` is mainly used internally to ensure that abundances are loaded when they are needed without wasting time to reload them when they're already there.

> Example: If I wanted to load H3+ abundance from the 5e5 yr time step, I could do this:
> ```
> cmod.grab_mol('H3+',times=5e5)
> ```
> * If I've loaded H3+ in a previous session, Chemvene will find ``limefg_H3+/`` and load abundances from the file corresponding to the time step closest to 5e5 years.
> * If this is the first time loading H3+, Chemvene will read from ``*.rout`` files and store abundances in ``limefg_H3+/`` for later.
> * If I'm crazy and somehow am loading H3+ for the second time in the same session, Chemvene will do nothing, because I already have what I want.
> > Either way, after this method call I will have access to H3+ abundances for the time step closest to 5e5 yr.

### Loading Radiation Fields

Radiation fields can be loaded using the ``load_field`` method and providing a field name (e.g. 'uv' or 'xray').

To view a list of available fields, try this:
```
print(cmod.inp_paths)
```
Here's what that outputs for the test model included in this repository:
```
{'spec': '/home/.local/lib/python3.7/site-packages/chemvene/test_files/rspecies_HHe.dat',
 'reac': '/home/.local/lib/python3.7/site-packages/chemvene/test_files/rreacs_HHe.dat',
 'uv': '/home/.local/lib/python3.7/site-packages/chemvene/test_files/uv_photons_small.dat',
 'xray': '/home/.local/lib/python3.7/site-packages/chemvene/test_files/xray_photons_small.dat',
 'isrf': None,
 'rn': None}
```
``inp_paths`` is a dictionary of paths to input files stored in the base chemical code directory. Besides the species list (`spec`) and reaction network (`reac`), all the keys with values that aren't `None` are viable radiation fields that can be loaded with `load_field` (e.g. `load_vield('uv')`).

If all the values in `inp_paths` are `None`, double check that the base chemical code directory is a valid path and that it contains the radiation field files you expect. You can set the global base directory with `chemvene.set_base_directory('path/to/myChemCode/')` or provide a valid path when instantiating (e.g. `cmod = chem_mod('path/to/myModel',base_dir='path/to/myChemCode/')`).

### Loading Reaction Rates

There are a few convenience methods for visualizing reaction rates which are described in the next section. For these methods, reaction rates don't need to be explicitly loaded beforehand. However, if you want to handle disk-wide rates for specific reactions, you'll have to load the rates using the `load_reac` method. Note that reaction rates can only be loaded for species whose reactions were tracked during chemical code execution. To see if your chemical model has reaction rates tracked, look in the directory `path/to/myModel/e1/rates/`.

`load_reac(strmol,reacs,[times=None,radii=None,zones=None])` loads rates for reactions involving `strmol` that have reaction IDs in `reacs`. To cut down on load times, you can also provide `times`, `radii`, and `zones`. Reaction rates are stored in files by radius, so providing specific radii to load rates for is the best way to speed up loading.

