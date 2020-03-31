### Launch Jupyter Notebook on Great from Local Machine

An alternative to using the JupyterHub instance is tunneling into Jupyter Notebook on Great from your local machine. Sometimes, Jupyter Notebook on Chrome in MARS is VERY laggy, so here is a way to tunnel in directly and launch the notebook from your local machine's browser. 

**MAC/Linux OS**

Next you will use secure shell to allow a tunnel from your remote host (great) to your local machine. Launch terminal and TYPE:

```
ssh -L localhost:8888:localhost:8889 username@great.eri.ucsb.edu 
```

8888 being the port on your LOCAL MACHINE and 8889 being the port on your REMOTE MACHINE (e.g. great)

**Windows OS**

In Windows Powershell (or equivalent), TYPE: 

```
ssh -L localhost:8888:localhost:8889 username@great.eri.ucsb.edu
```

You will be prompted to enter your password for great. 

Then type in terminal:

```jupyter notebook --no-browser --port=8889 ```

This will launch jupyter through the port on the REMOTE MACHINE (8889) but tell it to not use the browser on the remote machine. Thanks to the tunnel we opened from the LOCAL MACHINE (port 8888) to the REMOTE MACHINE (port 8889), we can now use Jupyter Notebook in our local machines's browser. To do that, open your browser (e.g. Chrome, Safari etc.) on your local machine and type:

``` localhost:8888 ```

**Note: You can add in an alias to your .cshrc for quick access to jupyter notebook. For example:**

```alias jupnote jupyter notebook --no-browser --port=8666 ```