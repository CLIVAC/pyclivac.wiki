## What is Conda?
*Conda* is a package and environment manager, which is used to:

- install Python packages on your computer;
- create and manage multiple Python environments, each containing a different set of packages.


#### Anaconda vs. Miniconda
The conda package manager can be installed using either the `Anaconda` distribution or the `Miniconda` distribution; however, there are several key differences between the two installations.  
- `Anaconda` installs over 150 pre-configured Python packages (many of which will not be used). It also installs Anaconda Navigator (a GUI tool) and several other tools that you will likely never use.  
- `Miniconda` is a slimmed down version of Anaconda that only contains the conda package manager and the Python base environment (i.e., the root environment).  
`Miniconda` is generally the preferred installer because it minimizes the time and space needed for installation and limits possible conflicts between packages. See the "Setup your Pyclivac Environment" page for instructions on installing Miniconda on `great.eri.ucsb.edu`.  

#### Base and Additional Environments
Miniconda sets up two things: **conda** (the package manager) and the **base environment**. The base environment contains a certain version of Python and some basic packages. Later, you can create **additional environments** (such as the `pyclivac` environment) that may contain different versions of Python and a different sets or versions of packages. You can create as many additional environments as you want, and name them whatever you want. 

#### Why use conda environments?
Conda environments provide a way to manage dependency conflicts between third-party packages, which can become a major issue when working with Python. Because each additional environment is independent, you can make changes to one environment without messing up another. This means that you can install a new package or update Python in one environment without "breaking" your installation for all of your scripts.

When getting started with Python, it is fine to use the `pyclivac` environment as your main "working" environment. However, it is common for programmers to create a new environment for each project they work on. For example, you may create a separate environment for each chapter of your dissertation.  

Other benefits of using environments:  
- collaborating with others  
- making your work reproducible  
- reusing scripts or code after some time  

## Managing Environments

#### Conda basics

- To get a detailed list about the current conda environment (conda version, Python version, active environment, environment directories directories, etc.):  
```conda info```  
 
- To update to the latest version of conda:  
```conda update conda```  

#### Create a new environment
It is recommended to use YAML files for creating and updating your additional environments. A YAML is a text file with a `.yml` extension. There are three parts to the yml file:
1) **Environment name**
2) **Channels:** this list tells conda where to look for packages. Channels can be thought of as separate online repositories of packages. It is highly recommended to use the `conda-forge` channel over the default channels. 
3) **Dependences:** third party libraries or packages such as `numpy`, `matplotlib`, and `pandas`. For each dependency listed, conda will download that package as well as its dependencies. One of the greatest strengths of conda is its "behind-the-scenes" handling of dependency issues.

#### List your environments
```
conda env list
```
This command will print a list of all your conda environments (base and additional). The active environment will be marked with an asterisk (*).

#### Activating and deactivating environments
- The base environment is typically activated by default when you open a new terminal window. To activate an additional environment (e.g. `pyclivac`):  
```conda activate pyclivac```  

- To switch from `pyclivac` to another environment named `wrf-py`:  
```conda activate wrf-py```  

- To deactivate your current environment and return the base environment:  
```conda deactivate```  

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
```conda update <package_name>```  

#### Deleting an environment


#### Changing the command prompt



#### Best practices
- Keep your base environment clean -- only install new packages in additional environments.
- **Never** delete your base environment.
- Keep your `.yml` files organized. These files can be stored anywhere on your computer (conda only uses them when you tell it to). For example, I've created a `conda-envs` folder in my home directory where I maintain current versions of my environment files. It is also useful to develop a naming convention for these files. 


## References
- Conda user guide: Managing Environments (https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html#managing-environments)  
- "Why You Need Python Environments and How to Manage Them with Conda" (https://www.freecodecamp.org/news/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c/)  