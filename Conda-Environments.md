## What is Conda?
*Conda* is a package and environment manager, which is used to:

- install Python packages on your computer;
- create and manage multiple Python environments, each containing a different set of packages.


#### Anaconda vs. Miniconda
The conda package manager can be installed using either the `Anaconda` distribution or the `Miniconda` distribution; however, there are several key differences between the two installations.  
- `Anaconda` installs over 150 pre-configured Python packages (many of which will not be used). It also installs Anaconda Navigator (a GUI tool) and several other tools that you will likely never use.  
- `Miniconda` is a slimmed down version of Anaconda that only contains the conda package manager and the Python base environment (i.e., the root environment).  
`Miniconda` is generally the preferred installer because it minimizes the time and space needed for installation and limits possible conflicts between packages. See the "Setup your Pyclivac Environment" page for instructions on installing Miniconda on `great.eri.ucsb.edu`.  

#### Conda basics
To verify conda installation: 
```conda info```   
To update conda:  
```conda update conda```

## Environments, Packages, and Channels
- **Packages:** third party libraries such as numpy, matplotlib, and pandas. Packages are also known as _dependencies_
- **Channels:** 
- **Environments:** ...

#### Base and Additional Environments
Miniconda sets up two things: conda (the package manager) and the base environment. The base environment contains a certain version of Python and some basic packages. Later, you can create additional environments (such as the pyclivac environment) that may contain different versions of Python and collection of packages. You can create as many additional environments as you want, and name them whatever you want. 

## Managing Environments

#### Create a new environment

#### List your environments
`conda env list`

#### Activating and deactivating environments
...

#### Updating an environment
To update an environment if you need to update a package or add a new package to an environment, do the following:

1. If adding a new package to your environment, edit your **pyclivac_environment.yml** file
   * If package is not available through conda or conda-forge, add the package in the following way:
```
name: env_name
channels:
  - conda-forge
  - defaults  
dependencies:
  - python=3.7
  - pip
  - pip:
    - packagename
```
2. Save and close your **.yml** file. 

3. Update the environment based on the **.yml** file by running in the terminal (make sure you are in your base environment before updating). 
```
conda env update -n pyclivac --file pyclivac_environment.yml
```

To update a single package in the **active** environment:
`conda update <package_name>`

#### Deleting an environment
...

#### Changing the command prompt
...

## References
...