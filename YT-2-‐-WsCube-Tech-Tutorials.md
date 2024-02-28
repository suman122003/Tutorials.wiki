# WsCube Tech Tutorials

YouTube - https://www.youtube.com/@wscubetech

Website - https://www.wscubetech.com/
## Basic Python
### Python part 1 [file](Basic_Python_WsCube_Tech/Python_part_1_WsCube_Tech.ipynb)

## Data Analysis
### NumPy Tutorials [file](Data_Analysis_WsCube_Tech/Numpy_WsCube_Tech.ipynb)
Video Link: https://youtu.be/-TYSM0CDA4c.

Numpy is the fundamental package for scientific computing in python. It's a python library that provides multidimensional array object and various derived objects.

To import:
```python
import numpy as np
```

* **Special numpy arrays** (`np.zeros`, `np.ones`, `np.empty`, `np.eye`, `np.arange`, `np.linspace`)

* **Arrays with random numbers** (module: `np.random`, functions: `.rand`, `.randn`, `.randf`, `.randint`)
* **Data types of numpy array** (A list of all types is given in the file. dtypes as *function*.)
* **Axes in numpy arrays** (for 2d array, the axes are `axis=0` and `axis=1`)
* **Operations on numpy arrays**
    - `.shape`, `.reshape`
    - Arithmetic operations (`np.min`, `np.max`, `np.argmin`, `np.cumsum`)
* **Broadcastening**
* **Indexing and slicing**
    - Indexing (Along an axis, the indices are `[0,1,2,3,4]` or `[-5,-4,-3,-2,-1]`.)
    - Slicing (`array[starting index : stopping index : step]`)
* **Iterating numpy arrays** (`np.nditer`, `np.ndenumerate`)
* **copy vs new in numpy** (`.copy`, `.view`)
* **join and split** (`np.concatenate`, `np.stack`, `np.hstack`, `np.vstack`, `np.dstack`, `np.array_split`)
* **Numpy array functions**
    - search (`np.where`)
    - searchsorted (`np.searchsorted`)
    - sort (`np.sort`)
    - filter array
    - shuffle (`np.shuffle`)
    - unique (`np.unique`)
    - resize, flatten, ravel (`np.resize`, `np.flatten`, `np.ravel`)
    - insert, append (`np.insert`, `np.append`)
    - delete (`np.delete`)
* **Numpy - matrix** (`np.matrix`)
    - **matrix functions** (`np.transpose`, `np.swapaxes`, module: `np.linalg`, functions: `.det`, `.inv`, `.matrix_power`, `.matrix_rank`)

### Pandas Tutorials [file](Data_Analysis_WsCube_Tech/Pandas_Tutorial_in_3_hours_WsCube_Tech.ipynb)
Video Link: https://youtu.be/kQQaO5Cm5AI.

Basic info about data analysis and pandas are given in the file.

* **Data Analysis, python libraries for data analysis**
* **pandas**

To import:
```python
import numpy as np
import pandas as pd
```
* **Data structure in pandas - Series (1D), DataFrame (2D), Panel (3D)**
* **Arithmetic operations**
* **insert** (`.copy`, `.insert`)
* **delete** (`.pop`)
* **csv files**
    - write (`.to_csv`)
    - read (`pd.read_csv`)
* **pandas functions** (`.head`, `.tail`, `.index`, `.index.array`, `.columns`, `.sort_index`, `.describe`, `.to_numpy`, `np.asarray`)
    - loc and iloc (`.loc`, `.iloc`, `.drop`)
    - Handling missing data
    - dropna (`.dropna`)
    - fillna (`.fillna`)
    - replace (`.replace`)
    - inerpolate (`.interpolate`)
    - merge (`pd.merge`)
    - concat (`pd.concat`)
    - join (`.join`)
    - append (`.append`)
    - groupby (`.groupby`, `.get_group`)
    - Reshape functions
    - melt (`.melt`)
    - pivot (`.pivot`)
    - pivot_table (`.pivot_table`)
* excel files in pandas

### Matplotlib Tutorials [file](Data_Analysis_WsCube_Tech/Matplotlib_WsCube_Tech.ipynb)
Video Link: https://youtu.be/7VAFU88VGlo.

To import:
```python
import numpy as np
import matplotlib.pyplot as plt
```

* **Data visualization (in python)**
* **Matplotlib**
* **Matplotlib Graphs**
    - linear plot (`plt.plot`)
    - scatter plot (`plt.scatter`)
    - bar plot (`plt.bar`)
    - stem plot (`plt.stem`)
    - step plot (`plt.step`)
    - histogram plot (`plt.hist`)
    - area plot (`plt.stackplot`)
    - box plot (`plt.boxplot`)
    - pie plot (`plt.pie`)
    - fill_between plot (`plt.fill_between`)
* **subplot** (`plt.subplot(nrows, ncols, index)`)
* **savefig** (`plt.savefig(filename, dpi=600)`)

* **Axes in graphs**
    - `plt.xlim`, `plt.ylim` or `plt.axis`
    - `plt.axhline`, `plt.axvline`
    - `plt.xticks(array, labels=array)`, `plt.yticks`

Example:
```python
x11 = np.linspace(0,15,100)
y11 = np.cos(x11)
plt.plot(x11, y11)
xtk = np.arange(0,7)*np.pi/2
lbls1 = [0,'$\pi$/2','$\pi$','3$\pi$/2','2$\pi$','5$\pi$/2','3$\pi$']
ytk = np.array([0,-1,-3**0.5/2,-1/2**0.5,-0.5,1,3**0.5/2,1/2**0.5,0.5])
plt.xticks(xtk, labels=lbls1)
plt.yticks(ytk)
#plt.xlim(0, 3*np.pi+0.5)
#plt.ylim(-1.1,1.1)
plt.axis([0, 3*np.pi+0.5, -1.1, 1.1])
plt.grid()
plt.show()
```
* **Texts in graphs**
    - `text`: add text at an arbitary location of axes
    - `annotate`: add an annotation with an optional arrow at an arbitary location of axes
    - `xlabel`: add a label to the axes's x-axis
    - `ylabel`: add a label to the axes's y-axis
    - `title`: add a title to the axes
    - `legend`: `loc`= `best` or values between 0 to 10

### Seaborn Tutorials [file](Data_Analysis_WsCube_Tech/Seaborn_WsCube_Tech.ipynb)
Video Link: https://youtu.be/XPXYyr3eN0s

To import:
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
sns.set_style('whitegrid')
```

* **Data visualization in python**

* **Seaborn** (graphs, dependency)
    - lineplot (`sns.lineplot`)
    
    - Messi and Ronaldo (CR7) stats
    - barplot (`sns.barplot`)
    - histogram plot (`sns.displot`)
    - scatterplot (`sns.scatterplot`)
    - heatmap (`sns.heatmap`)
    - countplot (`sns.countplot`)
    - violin plot (`sns.violinplot`)
    - pair plot (`sns.pairplot`)
    - strip plot (`sns.stripplot`)
    - box plot (`sns.boxplot`)
    - factor plot (`sns.factorplot`)
    - cat plot (`sns.catplot`, `kind`: categorial scatter (`strip`, `swarm`), estimate (`point`, `bar`, `count`), distribution (`violin`, `box`, `boxen`) plots)
    - styling plot (all `pallete` values, `sns.set_style('whitegrid')`, `sns.despine`: removes axes spines, `plt.xticks(rotation=30)`)
    - multiple plots (`sns.FacetGrid`, `fig.map`)

## Machine Learning
