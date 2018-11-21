Welcome to the FourierTransformerALPSCore wiki!  This page will explain the purpose of this code and how to install and run it.

# Purpose
This program uses the GFtools library from ALPSCore and the Cluster library from DMFT to Fourier transform Greens functions produced by the DMFT code.  Currently the code reads in a Greens function in Matsubara / momentum space, and outputs the transformed Greens function in Matsubara / real space, imaginary Time / momentum space, and imaginary time / real space.

The transformations are performed in the following orders:

![f1]

![f2]

The transformation from Matsubara / momentum space to Matsubara / real space was written for this program.  The other transformations are done with code contained in the DMFT cluster library.

# Installation
This code depends on ALPSCore and DMFT.  Once you have those libraries installed, you can compile this code by:
1. `git clone` this repo
2. `cd` into the repo and make a build directory, ex `mkdir 000build`
3. `cd` into the build directory and run `cmake`.  You will need to provide `cmake` with the locations of your ALPSCore and DMFT installations.  For example, 
`cmake -DALPSCore_DIR=/home/oryx/ALPSCore_Joe/install/share/ALPSCore/ -DDMFT_DIR=/home/oryx/ALPSCore_Joe/install/ -DCMAKE_INSTALL_PREFIX=/home/oryx/ALPSCore_Joe/install/ ..`

# Running the Code


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=G(i\omega_n,k,k'){\rightarrow}G(i\omega_n,x_1,x_2)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=G(i\omega_n,k,k'){\rightarrow}G(\tau,k,k'){\rightarrow}G(\tau,x_1,x_2)