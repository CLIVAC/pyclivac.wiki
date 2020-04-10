## What is Conda?
*Conda* is a package and environment manager, which is used to:

- install Python packages on your computer;
- create and manage multiple Python environments, each containing a different set of packages.


#### Anaconda vs. Miniconda
...

#### Conda basics
To verify conda installation: `conda info`   
To update conda:  `conda update conda`

## Environments, Packages, and Channels
- **Packages:** ...
- **Channels:** ...
- **Environments:** ...

#### Why use conda environments?
...

#### Base Environment and Additional Environments
...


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