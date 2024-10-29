Date: 23/09/2024

1) Asma reporting on [this](https://github.com/clessig/atmorep/issues/47) issue. Ilaria tried reproducing it on `iluise/head` but can not reproduce the problem. Asma will try to run the same code using a `develop` branch from scratch. 

2) Nishant is getting up to speed with the code. Discussed [this](https://github.com/clessig/atmorep/issues/42) issue about adding orography and land sea masking. Nishant will re discuss with David G. and eventually close the issue given that ti was already tried in the past.  

3) Julius reported problems when downloading the data from meteo cloud with the instructions given there. He will contact Enxhi who is the responsible for these tasks. 

4) Simon is actively working on having a parallelized version of the `atmorep_read_data` interface in the analysis code: [issue](https://github.com/iluise/atmorep_analysis/issues/3). He has a first prototype interface and hope to have a more stable version by the end of the month. 

5) Kacper tried to move the data I/O to xarray for an easier interface with the timestamps of their dataset. Too complicated for now so they ended up adapting the dataset to the provided zarr interface. He is reporting a general lack of flexibility in how the code adapts to different datasets.  

6) General agreement on the possibility to have an xarray based I/O for HClimRep on top of atmorep, maybe as an inherited class. To be discussed in one of the next road map meetings. 

 

