###  This is a cjones personal list of how-to notebooks

**jupyter notebooks**
* **era5.0.z500.bandpass**
* > ERA5 band-pass anomalies using cdo commands 
> > * > > cdo changes calendar from datetime64 to cftime
> > * > > example of how to remove 29 Feb

* **era5.6.svd.notrend.subseas**
> > * > how to create mask array and add to dataset
> > * >  xarray.rolling

* **era5.4.svd.wtrend.fseas**
> > * > crop data to seasons using (IDL) calendar 
> > * > many places for optimizations (loops)
* ** slp.0.read**
> > * > read multiple ERA5 slp files 
> > * > compute daily anomalies
> > * > mslp anomalies pressure gradients

* * slicing
> > f1 = xr.open_mfdataset(filenames).sel(time=slice("1948-01","2020-12"),lat=slice(20,-20))

* * dataarray
filenames  = '/glade/work/cjones/sst.mnmean.nc' 
f1 = xr.open_dataset(filenames,chunks=None).sel(lat=slice(20,-20))
sst = f1['sst']

* plt.figure(figsize=[16., 5.])
sst.sel(lat=40,lon=200,method='nearest').plot()

* * mask arrays: xmca.0.z500.fwi.anom

* * dir (f1) lists all classes

***
* ERA5.precip: creates netcdf dataarrays, pandas ctime, concatenation from IDL files

***
* ERA5.mFFWI: xarrays manipulations
* * t2dly = t2.resample(time='1D').mean() 
* * camp.0.prep  for pandas dataframes, conversion of IDL strings

***
* hdwi.prod: xarray manipulations, datasets creation for WRF

*** 
xwrf xarray package for WRF
* labfees/python/xwrf-package-test

*** 
ufunc applied to xarray
* labfees/python Weibull-test

***
dask client 
* labfees/wrf/lab.2.seas.percentiles
