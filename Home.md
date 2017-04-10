Welcome to the CASA_eMERLIN_pipeline wiki!

The wiki will hold many different things, such as usage of pipeline, coding ethics and install instructions for the various software needed. 

Before making any changes please follow the link on how to use Github efficiently: [[Coding Practices|Coding Practices]]

The various meeting minutes can be found [[here | Minutes]]:

The test data used to develop the pipeline can be downloaded from the below links.

**Small tests**

[TEST1_L](http://almanas.jb.man.ac.uk/jmoldon/emerlin/CASA_pipeline/test_files/TEST1_L/DATA/TEST1_L.fits) (12MB)

[TEST2_C1](http://almanas.jb.man.ac.uk/jmoldon/emerlin/CASA_pipeline/test_files/TEST2_C1/DATA/TEST2_C1.fits) (14MB)

[TEST3_K](http://almanas.jb.man.ac.uk/jmoldon/emerlin/CASA_pipeline/test_files/TEST3_K/DATA/TEST3_K.fits) (19MB)

[TEST4_3s](http://almanas.jb.man.ac.uk/jmoldon/emerlin/CASA_pipeline/test_files/TEST4_3s/DATA/TEST4_3s.fits) (236MB) (Three sources: Target, Phase calibrator, 1407+284)

[TEST5_4s](http://almanas.jb.man.ac.uk/jmoldon/emerlin/CASA_pipeline/test_files/TEST5_4s.fits) (21GB) (Four sources: Target, Phase calibrator, 1331+305,1407+284, L band).

**Mixed mode**
It is mixed mode and a summary of the spws and a listobs output are below each link: 

[L-Band/1.4GHz](http://www.jb.man.ac.uk/~radcliff/exchange/CASA_pipeline/test_data/L-band_20140207_2/) (~160GB)

or using wget:

    wget -r -np http://www.jb.man.ac.uk/~radcliff/exchange/CASA_pipeline/test_data/L-band_20140207_2/

* spw 0 = 16MHz (spectral line)
* spw 1 = 32MHz (spectral line)
* spw 2-7 = 64MHz (continuum)

[C-Band/5GHz](http://www.jb.man.ac.uk/~radcliff/exchange/CASA_pipeline/test_data/C-band_20140130/) (~156GB)

or using wget: 

    wget -r -np http://www.jb.man.ac.uk/~radcliff/exchange/CASA_pipeline/test_data/C-band_20140130/

* spw 0-3 = 128MHz (continuum) 
* spw 4 = 16MHz (spectral line)
* spw 5-7 = 32MHz wide (spectral line)