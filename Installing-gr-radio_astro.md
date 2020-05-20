Welcome to the gr-radio_astro wiki!


# Installing gr-radio_astro for GNURadio 3.7

[Installation Instructions](https://github.com/WVURAIL/gr-radio_astro/wiki/Installing-for-GNURadio-3.7)

***

# installing gr-radio astro for GNUradio 3.8

GNURadio 3.8 is the latest GNURadio version, the package has been completely reworked to work with GNURadio 3.8 and python 3. Currently only spectrometer_w_cal.grc is the only application tested 

_Note: on Ubuntu 20.04 GNUradio 3.8 is installed by default_

***

### Aside: Installing GNURadio in Ubuntu 20.04
* Open **Terminal**
* run `sudo apt install gnuradio gr-osmosdr airspy python3-h5py python3-ephem`

***

## Installing the latest tested build
* Unzip the build release and move to the unzipped  `gr-radio_astro` folder
* make a build directory `mkdir build`
* run the following in the `build` directory
`cd mkdir`
`cmake ..`
`sudo make`
`sudo make install`
`sudo ldconfig`

## Installing from github

* Open **Terminal**
* Clone the repository 
`git clone https://github.com/WVURAIL/gr-radio_astro.git` 
* switch to the GNURadio 3.8 development branch
`git checkout gr38`
* make a build directory `mkdir build`
* run the following in the `build` directory
`cd mkdir`
`cmake ..`
`sudo make`
`sudo make install`
`sudo ldconfig`





