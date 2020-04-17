## What is Conda?
Conda is a package and environment manager, which is used to:

- install Python packages on your computer;
- create and manage multiple Python environments, each containing a different set of packages.


#### Anaconda vs. Miniconda
The conda package manager can be installed using either the `Anaconda` distribution or the `Miniconda` distribution; however, there are several key differences between the two installations.  
- `Anaconda` installs over 150 pre-configured Python packages (many of which will not be used). It also installs Anaconda Navigator (a GUI tool) and several other tools that you will likely never use.  
- `Miniconda` is a slimmed down version of Anaconda that only contains the conda package manager and the Python base environment (i.e., the root environment).  

`Miniconda` is generally the preferred installer because it minimizes the time and space needed for installation and limits possible conflicts between packages. See the "Setup your Pyclivac Environment" page for instructions on installing Miniconda on `great.eri.ucsb.edu`.  


#### Base and Additional Environments
Miniconda sets up two things: **conda** (the package manager) and the **base environment**. The base environment (also known as the "root environment") contains a certain version of Python and some basic packages. Later, you can create **additional environments** (such as the `pyclivac` environment) that contain different sets of packages and/or a different version of Python.  

![](https://cdn-media-1.freecodecamp.org/images/z0aTVunjlzFF9lz9SaJNKna8L2z9lVVecu2q)  


#### Why use conda environments?

Conda environments provide a way to manage dependency conflicts between third-party packages, which can become a major issue when working with Python. With conda, you can create separate environments to access different versions of Python and/or different packages. Environments are independent from each other, so making a change in one environment will not affect or "mess up" your other environments. This means that you can install or update a package in one environment without breaking other installations or scripts that rely on an older version. 

When getting started with Python, you can just use the `pyclivac` environment as your main working environment. However, it's common for programmers to create a new environment for each project they work on. For example, you may decide to create a separate environment for each chapter of your dissertation.  

Other benefits of using environments:  
- collaborating with others  
- making your work reproducible  
- running older scripts/code


## Managing Environments

### Conda basics

- **To verify conda installation** and check the version number:   
```
conda info
```  
Also returns information about the active environment, Python version, etc.  
  
  
- **To list all of your conda environments:**  
```
conda env list
```
The active environment will be marked with an asterisk (*).  


- **To list all of the installed packages** in the currently active environment:  
```
conda list
```  


### Create a new environment

It is recommended to use YAML files for creating and updating your additional environments. A YAML file is a text file that contains a list of packages you want in the new environment and which channels to prioritize downloading them from. There are three parts of the `.yml` file:  

1) **Name:** the name of your environment.
2) **Channels:** this tells conda where to look for packages. It is generally recommended to use the `conda-forge` channel.
3) **Dependencies:** a list of all the third party packages that you want in your new environment (e.g., `numpy`, `matplotlib`, `pandas`). If a package is not available through conda, then you can add it under `pip` (e.g., `some-package`).

Here's a simple example of a `.yml` file:
```
name: env_name
channels:
  - conda-forge
  - defaults  
dependencies:
  - python=3.7
  - numpy
  - matplotlib
  - pip
  - pip:
    - some-package
```


**To create an environment from the YAML file** (`environment.yml`):  
```
conda env create -f environment.yml
```  

### Activating and deactivating environments

- The base environment is typically activated by default when you open a new terminal window. To activate an additional environment (e.g. `pyclivac`):  
```
conda activate pyclivac
```  

- To switch from `pyclivac` to another environment named `wrf-py`:  
```
conda activate wrf-py
```  

- To deactivate your current environment and return the base environment:  
```
conda deactivate
```  

### Updating an environment
You may need to update your environment for a variety of reasons. For example, it may be the case that:
* one of your packages just released a new version 
* you need to add a new package
* you have found a better package and no longer need the older package (add new dependency and remove old dependency).   
If any of these occur, all you need to do is update the contents of your .yml file accordingly and then run the following command (must be in the same directory as the .yml file):
```
conda env update -n pyclivac --file pyclivac_environment.yml --prune
```

To update a single package in the **active** environment:
```
conda update <package_name>
```  


## Best practices
- Keep your base environment clean (only install new packages in additional environments). Also, _never_ delete your base environment.
- Keep your `.yml` files organized. These files can be stored anywhere on your computer (conda only uses them when you tell it to). For example, I've created a `conda-envs` directory where I maintain current versions of all my environment files.


## References
- Conda user guide: Managing Environments (https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html#managing-environments)  
- "Why You Need Python Environments and How to Manage Them with Conda" (https://www.freecodecamp.org/news/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c/)  
- https://towardsdatascience.com/environment-management-with-conda-python-2-3-b9961a8a5097
