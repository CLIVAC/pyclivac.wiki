### Installing Miniconda on Great

**1. Open terminal (through fastX or use SSH to logon to Great).**  

**2. Switch to your `sbarc` directory.**

``` cd /home/sbarc/students/<your_username> ```

* Replace `your_username` with your username.

**3. Download the Miniconda installer for Linux**  
Download ["Miniconda Linux 64-bit" with Python 3.7](https://docs.conda.io/en/latest/miniconda.html) by typing the following in your terminal:
 ```
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

**4. Install miniconda by typing the following into your terminal:** 
```
bash Miniconda3-latest-Linux-x86_64.sh
```
   * Include "bash" regardless of whether or not you are using the Bash shell
   * Follow prompts on installer screens. Scroll down and enter 'yes' to accept the license terms.

**4. Specify the install location**  
When prompted to accept or change the default install location, it is recommended that you change the install location to your `sbarc` directory: 
```
/home/sbarc/students/<your_username>/miniconda3 
```
   * Replace `your_username` with your username 
    
**5. Prompt to run conda init (y/n):** 
   * 'yes' : conda will modify your shell scripts (recommended)
   * 'no' : conda will not modify shell scripts. You can initialize later (after the installation process) by running the following commands:
```
  source <path/to/conda>/bin/activate
  conda init
```

**6. Message is displayed when installation is complete.** 

**7. Add the following line to your `~/.cshrc` file:** 
```
source /home/sbarc/students/username/miniconda3/etc/profile.d/conda.csh 
```
   * Replace `</home/sbarc/students/username>` with the path to your install location.
   * Note: You can edit your ~/.cshrc file with vim, emacs, nano, or whatever text editor you prefer.

**8. Close the terminal and open a new window for the installation to take effect.** 
   * Test your installation:
```conda info```
    

### Clone the Pyclivac Repository

**1. Create your [github](github.com) account or login to your existing one.**  
If you are a student, you are elgible for the [Github Student Developer Pack](https://education.github.com/pack), which gives you access to a Free Github Pro account while you are a student. 

**2. In terminal on Great, make a new directory that you would like to clone the Pyclivac Repository into.**  
(Recommended: `/home/sbarc/students/username/repos`)

**3. Clone the Pyclivac repository:**  

```git clone https://github.com/CLIVAC/pyclivac.git```


### Create a new conda environment
Next we need to create a conda environment for pyclivac which will allow us to install packages that will be used for our python scripts. The following give instructions on creating an environment from a YAML file (best practice):

**1. Locate the environment file for pyclivac called **pyclivac_environment.yml** that includes the following:** 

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

**2. Create a new environment from `pyclivac_environment.yml`:**  

```conda env create -f pyclivac_environment.yml ```

  * The first line of the YAML file sets the environment's name.

**3. Activate the new environment:**  

```conda activate pyclivac ```


### Install Python Kernel for Jupyter Notebook

Now we will install a Kernel named "Python (pyclivac)" for JupyterHub. The kernel provides the programming language support in Jupyter and allows you to run cells within a notebook. We will create a kernel that uses our pyclivac conda environment as the programming language. 

```
python -m ipykernel install --user --name pyclivac --display-name "Python (pyclivac)"
```
The `--name` value is used by Jupyter internally. These commands will overwrite any existing kernel with the same name. `--display-name` is what you see in the notebook menus.


### Use JupyterHub on Great
**1. Log on to [great through the JupyterHub](https://great.eri.ucsb.edu:8004/)** 
  * If you are not connected to the ERI network, you must connect with the VPN before you can login. 

**2. Open a new Jupyter Notebook by going to "New" and then selecting "Python (pyclivac)" (under Notebook).**
  * You can also access terminal in JupyterHub by going to "New" and then selecting "Terminal.

  * When you use Jupyter Hub with any of the notebooks from the Pyclivac repository, you can change the default kernel for the notebook you are using by selecting Kernel - Change Kernel - Python (pyclivac).

