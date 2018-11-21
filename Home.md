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

This command can be found in the `HowBuilt.txt` file in the repo.

4. Compile the program with `make`. If you wish you can also install it with `make install`.

# Running the Code
In order to run the code, you will need both a Greens function hdf5 file from DMFT and the parameter file used to run the DMFT iterations.  The repo comes with some such data to test the program in the `/test_data` subdirectory.  In order to run the code with this test data, you can do the following:
1. Copy the test G and parameter file into the build directory. 

`cp ../test_data/G0_omega_output .`

`cp ../test_data/paramfile .`

2.  Run the code and provide these files as inputs.

`./FT_ALPSCore --input G0_omega_output --paramfile paramfile`

3. You will get an error saying `Initialization of GF with the data of incorrect size`.  This is because the version of ALPSCore used to generate this data stored the Greens function tails in a 1D array rather than a multidimensional array reflecting the mesh sizes.  The code comes with a Python script to modify the Greens function file and fix this problem - you should be able to use it to correct your own Greens functions if you come across this error with your data.

`python fix_tails.py`

4. Now you should be able to run the transform code.

`./FT_ALPSCore --input G0_omega_output --paramfile paramfile`

5. If the code runs successfully, you will now have new files containing the transformed Greens function called `G0_omega_rs_output`, `G0_tau_ks_output`, and `G0_tau_rs_output`.


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=G(i\omega_n,k,k'){\rightarrow}G(i\omega_n,x_1,x_2)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=G(i\omega_n,k,k'){\rightarrow}G(\tau,k,k'){\rightarrow}G(\tau,x_1,x_2)