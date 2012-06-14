# Install Qt under Ubuntu

(Optional but recommended) Add the CRAN Ubuntu repository to your `/etc/apt/sources.list` file as per the [instructions on CRAN](http://cran.r-project.org/bin/linux/ubuntu/)

Then run
       
```bash
sudo apt-get update
sudo apt-get install libqt4-dev qt4-qmake cmake r-base-dev libcurl4-gnutls-dev
```

which will install all required packages, including current R versions.
