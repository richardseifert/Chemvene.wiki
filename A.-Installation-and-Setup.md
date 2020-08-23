## Installation

Chemvene can be installed with pip, conda, or by cloning this repository.

### 1. Installation with pip

```
pip install [--user] Chemvene
```

### 2. Installation with conda

```
conda install Chemvene
```

### 3. Local install

```
git clone https://github.com/richardseifert/Chemvene.git
cd Chemvene
pip install [--user] .
```

## Setup

To take full advantage of Chemvene, the path to your version of the chemical code should be provided using the `set_base_dir` function.
The base directory only needs to be set once, and Chemvene will look in this directory to find reaction networks and radiation models.

To set the base directory, start a Python shell or type the following in a python script and run.
```
import chemvene
chemvene.set_base_dir('path/to/myMasterChem/')
```