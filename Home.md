**Team**: Tessa Montini and Deanna Nash

## About Us
Pyclivac was created to help aid graduate students who study climate variations and changes to learn how to code in python. Pyclivac offers routines that help simplify climate plots and analysis techniques in a way that new users can understand and utilize to learn python for climate science.

## Motivation

Learning to code Python can be challenging. We wanted to create an environment that allows new graduate students to learn python and get real, applicable examples for climate science and meteorology under their belts right away!

**Tags**: *python*, *climate*, *meteorology*, *big data*


### Intended Users

- coders of all levels
- students, researchers, and faculty of the CLIVAC group at UCSB

### Data

We used the following data for our examples: 
- 2 m surface temperature data: [ERA-Interim](https://cdip.ucsd.edu/m/documents/data_access.html)
- NWS station data 

### Intended Workflow

1. Setup your own Miniconda distribution on great, setup the pyclivac environment, install the pyclivac kernel for use in JupyterHub (you only have to do this once)
2. Run simple examples in pyclivac.
3. Run advanced examples in pyclivac or start your own research!


### Setup Your Pyclivac Environment


#### What is Conda?

*Conda* is a package and environment manager, which is used to:

1. install Python packages on your computer;
2. create and manage multiple Python environments, each containing a different set of packages.


##### Installing Miniconda on Great

1. Log on to [great through the JupyterHub](https://great.eri.ucsb.edu:8004/)
  * If you are not connected to the ERI network, you must connect with the VPN before you can login. 

2. Open a terminal in JupyterHub by going to "New" and then selecting "Terminal.
3. Download the Miniconda installer for Linux: ["Miniconda Linux 64-bit" with Python 3.7](https://docs.conda.io/en/latest/miniconda.html) by typing the following in your terminal.
 ```
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
4. Install miniconda by typing the following into your terminal: 
```
bash Miniconda3-latest-Linux-x86_64.sh
```
   * Include "bash" regardless of whether or not you are using the Bash shell
   * If you did not download the installer to your Downloads directory, replace **~/Downloads** with the path to the file you downloaded.
   * Follow prompts on installer screens. Scroll down and enter 'yes' to accept the license terms.

5. When prompted to accept or change the default install location, you can specify the install location. For example, to change the install location to your sbarc directory (recommended?), enter the following:
```
/home/sbarc/students/username/miniconda3 
```

   * Replace **username** with your username

    
6. Prompt to run conda init (y/n):
   * 'yes' : conda will modify your shell scripts (recommended?)
   * 'no' : conda will not modify shell scripts. You can initialize later (after the installation process) by running the following commands:
```
  source <path/to/conda>/bin/activate
  conda init
```

7. Message is displayed when installation is complete. 

8. Add the following line to your .cshrc file:
```
source /home/sbarc/students/username/miniconda3/etc/profile.d/conda.csh 
```
   * Replace **</home/sbarc/students/username>** with the path to your install location.

9. Close the terminal and open a new window for the installation to take effect.
   * Test your installation:
```conda list```
    

#### Conda Environments
Next we need to create a conda environment for pyclivac and install a kernel for JupyterHub. The following give instructions on creating an environment from a YAML file (best practice):

1. create a yaml file named **pyclivac_environment.yml** that includes the following:

```
name: pyclivac
channels:
  - conda-forge
  - defaults  
dependencies:
  - python=3.7
  - pip
  - numpy
  - scipy
  - matplotlib
  - pandas
  - netcdf4
  - xarray
  - dask
  - bottleneck
  - cartopy
  - seaborn
  - cmocean
  - metpy
  - ipykernel
  - jupyter
```

2. Create a new environment from **pyclivac_environment.yml**:

```conda env create -f pyclivac_environment.yml ```

The first line of the **.yml** file sets the environment's name.

3. Activate the new environment:

```conda activate pyclivac ```

#### Install Python Kernel for Jupyter Notebook

1. Install Kernel named "Python (pyclivac)" for JupyterHub
```
python -m ipykernel install --user --name pyclivac --display-name "Python (pyclivac)"
```

The --name value is used by Jupyter internally. These commands will overwrite any existing kernel with the same name. --display-name is what you see in the notebook menus.

When you use Jupyter Hub you will need to change the default kernel for the notebook you are using by selecting Kernel - Change Kernel - Python (pyclivac).

#### Updating environments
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
